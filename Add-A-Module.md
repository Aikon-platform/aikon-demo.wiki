# Add a new module

First, read the [Architecture overview](https://github.com/Aikon-platform/aikon-demo/wiki/Architecture-Overview) that describes how the app and individual modules are structured.

--- 

## Module architecture

A django app, or module, is usually stuctured like this:

```
similarity/
├── migrations/  # all Django database migrations are here
├── templates/   # all Django HTML templates are here
├── admin.py     # registers the module for admins
├── apps.py      # define the Django `similarity` app
├── forms.py     # Django forms for this app
├── __init__.py  
├── models.py    # database models specific to this app
├── tasks.py     # background tasks
├── urls.py      # URLs accessible from this app
└── views.py     # views (=Web pages accessible from URLs defined above)
``` 

Unless another explicit filepath is provided, all filepaths are relative to the
root of a Django app (like `similarity`)

From a high-level view, an AIKON-demo module provides:
- a forms to start and manage a specific computer vision task
- templates to start tasks and view results
- database interactions (fetch a dataset, save a task to database, save its
    results to database)

---

## Define the module

1. Define your app in `apps.py`:

```py
from django.apps import AppConfig

class SimilarityConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "similarity"
```

2. Provide an admin interface

```py
from django.contrib import admin

from .models import Similarity

admin.site.register(Similarity)
```

3. In `front/demowebsite/settings/base.py`, add the module to `DEMO_APPS`
   so that it gets loaded when the app is deployed:
   ```py
   DEMO_APPS = [
    #...
    "similarity"
   ]
   INSTALLED_APPS += DEMO_APPS  # INSTALLED_APPS is the Django env variable that defines which apps get loaded in the project.
   ```

---

## Define your URLs

```py
from django.urls import path
from .views import *

# all URLs in the current app will be prefixed by `app_name`
app_name = "similarity"

# URLs available in the current app are in this list.
# they map a URL slug (`start` to a Django view (`SimilarityStart`)
urlpatterns = [
    path("start", SimilarityStart.as_view(), name="start"),
    # ...
]
```

---

## Define a form

Django forms map a Django Model (= database table) to an HTML form. It allows
to create/update/delete database rows from an HTML form.

```py
class SimilarityForm(AbstractTaskOnCropsForm):
    """Form for creating similarity analysis tasks."""

    def __init__(self, *args, **kwargs):
        # ...

    def save(self, commit=True):
        instance = super().save(commit=False)
        valgorithm = self.cleaned_data["algorithm"]

        parameters = {
            name: self.cleaned_data[f"{algorithm}_{name}"]
            for name in self.algorithm_forms[algorithm].fields
        }
        parameters["algorithm"] = algorithm

        # ...

        if parameters.get("use_transpositions"):
            parameters["transpositions"] = ["none", "rot90", "rot270", "hflip", "vflip"]

        instance.parameters = parameters

        if commit:
            instance.save()

        return instance
```

---

## Define a view

- `task_view_set` (in `tasking.views`) is a decorator that creates
    Create/Cancel/Delete and other management views for a given task
    - for example, it adds the `Start` task which is a `TaskStartView`,
        responsible for starting a task on the API side.
- `SimilarityMixin` defines available views for similarity tasks thanks to
    `task_view_set`.
- `SimilarityMixin.form_class` associates `SimilarityMixin` to the relevant
    Django form
- `SimilarityStart` inerits from `SimilarityMixin.Start`: it defines a view to
    start a task. 

```py
from tasking.views import task_view_set

@task_view_set
class SimilarityMixin:
    """
    Mixin for Similarity views
    """

    # which database model is associated to this view
    model = Similarity
    # which Django form is associated to this view
    form_class = SimilarityForm
    task_name = "Similarity"
    app_name = "similarity"
    # NOTE: set task_data to "dataset" in order to use dataset form template
    task_data = "dataset"

class SimilarityStart(SimilarityMixin.Start):
    # the html template, in `front/similarity/templates/similarity/start.html`
    template_name = "similarity/start.html"

    # get_context_data will make data available to the Django template
    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context["available_algorithms"] = AVAILABLE_SIMILARITY_ALGORITHMS
        return context
```

---

## Define HTML templates

### HTML

HTML templates for each form are found in 
`$MODULE_NAME/templates/$MODULE_NAME/`.  Typically, a module contains
`start.html` (extension of the base form to launch the task) and `results.html` (where results will be displayed after task completion).

### Svelte

All Svelte code is found in the module `aikon-demo/interface/`. 

Typically,
a Python module will have an adjacent Svelte module found in
`aikon-demo/interface/src/${MODULE_NAME}App/` (`SimilarityApp`, for example).

Each module has an extrypoint component: for example,
`aikon-demo/interface/src/SimilarityApp/components/SimilarityApp.svelte`. 

Those modules are made accessible in to Django templates by adding them to
the `DemoTools` Svelte app in `aikon-demo/interface/src/index.ts`:

```ts
import SimilarityApp from "./SimilarityApp/components/SimilarityApp.svelte";

(window as any).DemoTools = {
    initClusterViewer,
    initProgressTracker,
    initSimilarityApp,
    initImageGenericList,
    initDatasetImageBrowser,
    initSearchResults,
    initWatermarksForm
};
```

### Loading the Svelte app from Django

Since `DemoTools` is added to the `window` object, it can be accessed directly
without importing it: 

```html
<!-- similarity/templates/similarity/results.js -->

<div class="widen">
    <div id="matches" class="matches-viewer"></div>
</div>

<script type="text/javascript">
    document.addEventListener("DOMContentLoaded", () => {
        DemoTools.initSimilarityApp(
            document.getElementById("matches"),
            "{{ object.index_url|escapejs }}",
            "{{ object.similarity_matrix_url|escapejs }}",
            "browse",
            "{{ object.dataset.cleaned_metadata_url|escapejs }}"
        );
    });
</script>
```

---

## (optional) asynchronous tasks

In `similarity`, there are no asynchronous task.

Long running tasks should be defined as background processes using `dramatiq` 
in a `tasks.py` file to avoid blocking the app. An example of long running task 
is reading results sent by the API and saving them to database.

Here is an example of a background task from the `dticlustering` module. It
calls `DTIClustering.retrieve_results` which fetches results from the API using
HTTP queries and writes results to a Zip file.

```py
@dramatiq.actor()
def collect_results(experiment_id: str, result_url: str):
    """
    Download the results from the API and save them to the dticlustering.results_path
    """
    try:
        dticlustering = DTIClustering.objects.get(id=experiment_id)
    except Exception as e:
        print(
            f"[dticlustering.collect_results] Unknown DTIClustering: experiment_id doesn't match any record {e}"
        )
        return

    dticlustering.retrieve_results(result_url)
```

