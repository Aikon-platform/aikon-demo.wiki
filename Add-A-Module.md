# Add a new module

First, read the [Architecture overview](https://github.com/Aikon-platform/aikon-demo/wiki/Architecture-Overview) that describes how the app and individual modules are structured.

--- 

## Module architecture

A django app, or module, is usually stuctured like this:

```
similarity/
├── migrations/  # all Django database migrations are here
├── templates    # all Django HTML templates are here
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

## Define a form

Django forms map a Django Model (= database table) to an HTML form. It allows
to create/update/delete database rows from an HTML form.

```py
class SimilarityForm(AbstractTaskOnCropsForm):
    """Form for creating similarity analysis tasks."""

    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)

        available_algos = [
            algo
            for algo in SimilarityAlgorithm
            if algo.name in list(AVAILABLE_SIMILARITY_ALGORITHMS.keys())
        ]

        self.fields["algorithm"].choices += [
            (algo.name, algo.config.display_name) for algo in available_algos
        ]

        self.algorithm_forms = {
            algo.name: algo.config.form_class(prefix=f"{algo.name}_", *args)
            for algo in available_algos
        }
        for name, form in self.algorithm_forms.items():
            for field_name, field in form.fields.items():
                full_field_name = f"{name}_{field_name}"
                self.fields[full_field_name] = field

    def save(self, commit=True):
        instance = super().save(commit=False)
        algorithm = self.cleaned_data["algorithm"]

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



