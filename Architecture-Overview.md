# Architecture overview

---

## The stack 

AIKON-demo relies on:

- Python dev tools and package management: `uv`
- Web framework: `django`
- Frontend framework: `svelte`
- Task management: `dramatiq`
- Database: `sqlite`(in dev) and `postgresql` (in prod)
- Caching: `redis`
- Production builds: `docker`, `docker-compose` and `nginx`

--- 

## High level overview

```
├── api/      # computer vision API running on a GPU. Also used by AIKON-platform
├── docker/   # production builds
├── front/    # front end with GUI. interacts with the API
├── scripts/  # setup scripts
├── run.sh    # run the app
└── setup.sh  # setup the app
```

AIKON-demo is a Django app on which users can upload image datasets on which to run 
computer vision algorithms.
- `front/` provides a GUI and web interface for users
- `api/` is a computation API that receives data from the front and runs
    computer vision processes on it.

Below, we only present `front/`, and AIKON-demo in general only refers to the
frontend.

---

## Webapp structure

```
├── datasets/       # datasets are the internal representation of data uploaded by users.
├── demowebsite/    # Django app configuration
├── dticlustering/  # image clustering
├── interface/      # svelte components for the entire app 
├── pipelines/      # implements computer vision pipelins (used by watermark detection)
├── regions/        # image region extraction 
├── search/         # image search
├── shared/         # mostly admin views
├── similarity/     # similarity module
├── tasking/        # task management interface (start, stop, monitor CV tasks running on GPU
├── watermarks/     # watermark detection module
└── manage.py       # django admin scripts and entrypoint
```

The app follows a modular architecture:
- each type of computer vision processing has its own Django module
- all Svelte is hosted in a single folder, `interface/`. Even visualisations
    specific to a certain processing (i.e., `similarity` will go in the
    `interface/` module (`SimilarityApp/`)

---

## Structure of a module

Each module has roughly the same structure. In the following example, we take
the `similarity/` module for example.

```
similarity/
├── migrations/  # all Django database migrations are here
├── templates    # all Django HTML templates are here
├── admin.py     # registers the module (connects it to the main Django app)
├── apps.py      # define the Django `similarity` app
├── forms.py     # Django forms for this app
├── __init__.py  
├── models.py    # database models specific to this app
├── tasks.py     # background tasks
├── urls.py      # URLs accessible from this app
└── views.py     # views (=Web pages accessible from URLs defined above)
``` 

Django enforces a modular pattern, where your website is an app (called the
Django `project`) that bundles together modules that are themselves Django 
apps (called the Django `apps`).
- `apps.py` defines current module as a Django app
- `admin.py` registers the app in the Django project
- everything else in this module is the `similarity/` app's logic and 
   user interface
- in `front/demowebsite/settings/`, `INSTALLED_APPS` is used to load which
    Django apps will be used in the project.

For more info on Django's application pattern,  [see here](https://docs.djangoproject.com/en/6.0/ref/applications/)


