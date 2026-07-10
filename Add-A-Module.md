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

```py
# TODO
```
