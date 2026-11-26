# Task Forms
 
Frontend form that launches an API task.
 
--- 

## Pick an abstract task model

Each task in Django is an object associated to a database table. In Django's ORM, 
each of these objects is represented by a class subclassing `db.Model`, on which it is possible 
to perform CRUD operations (create/update/delete/read objects from the database). 

Each specific task (similarity, region extraction...) must subclass one of abstract classes below: 

| The task runs on | Base model | Extra field provided |
|---|---|---|
| A dataset of images | `AbstractAPITaskOnDataset("<prefix>")` | `dataset` |
| Crops (regions extracted from a dataset) | `AbstractAPITaskOnCrops("<prefix>")` | `dataset` + `crops` (FK to `Regions`) |
 
For example, the Similarity task subclasses `AbstractAPITaskOnCrops` ([`similarity/models.py`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/similarity/models.py)):

```python
from regions.models import AbstractAPITaskOnCrops
 
class Similarity(AbstractAPITaskOnCrops("similarity")):
    ...
```

---

## Task form class
 
Django forms are handled using classes. They control HTML forms, presented
below.

The form task for each of your tasks must inherit from `AbstractTaskOnDatasetForm` (it already handles the dataset fields). You can then add your parameters, and pack them into `instance.parameters` in `save()`:
 
[`regions/forms.py`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/regions/forms.py)
```python
from tasking.forms import AbstractTaskOnDatasetForm
 
class RegionsForm(AbstractTaskOnDatasetForm):
    class Meta(AbstractTaskOnDatasetForm.Meta):
        model = Regions
        fields = AbstractTaskOnDatasetForm.Meta.fields + ("model",)
 
    model = forms.ChoiceField(choices=[], widget=forms.RadioSelect)
 
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.fields["model"].choices = Regions.get_available_models()
 
    def save(self, commit=True):
        instance = super().save(commit=False)
        instance.parameters = {"model": self.cleaned_data["model"]}
        if commit:
            instance.save()
        return instance
```

---

## Define a Mixin for the task

Mixins bundle together different things:
- a task class (=a Django model, as seen above). In the example below, `SimilarityMixin.model`.
- a form class (which controls an HTML form).(`SimilarityMixin.form_class`)
- the name of the current Django app/module (`SimilarityMixin.app_name`) 
- task management, views providing different operations on a task. These views are generated using 
    the `@task_view_set` decorator on a Mixin
    (`Start`, `StartFrom`, `Status`, `Progress`, `Cancel`, `List`, `Monitor`…).
 
⚠️ Add `task_data = "dataset"` to add the dataset subform in the main task form
 
[`similarity/views.py`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/similarity/views.py#L22)

```python
from tasking.views import task_view_set
 
@task_view_set
class SimilarityMixin:
    model = Similarity
    form_class = SimilarityForm
    task_name = "Similarity"
    app_name = "similarity"
    task_data = "dataset"  # embeds the dataset form in start.html
```
 
Override a generated view when needed:

[`similarity/views.py`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/similarity/views.py#L26)
```python
class SimilarityStart(SimilarityMixin.Start):
    template_name = "similarity/start.html" # use specific template instead of default one
```

View [Add a module](https://github.com/Aikon-platform/aikon-demo/wiki/Add-A-Module) for more details.

---

## Base HTML templates
 
| File | Role |
|---|---|
| [`tasking/templates/tasking/start.html`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/tasking/templates/tasking/start.html) | Daufault start page; exposes `{% block form_content %}` |
| [`tasking/templates/tasking/task_form.html`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/tasking/templates/tasking/task_form.html) | Chooses `dataset_baseform.html` or `baseform.html` based on `task_data` |
| [`shared/templates/demowebsite/baseform.html`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/shared/templates/demowebsite/baseform.html) | Renders all form fields |
| [`shared/templates/demowebsite/dataset_baseform.html`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/shared/templates/demowebsite/dataset_baseform.html) | Same + dataset subform |
| [`shared/templates/includes/form/field_group.html`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/shared/templates/includes/form/field_group.html) | Loops over form fields with include/exclude filtering |
| [`shared/templates/includes/form/form_field.html`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/shared/templates/includes/form/form_field.html) | Renders one field with the right widget template |
 
### `included_fields` / `excluded_fields`
 
`field_group.html` filters fields by **name prefix** (via the `startswith` tag), using a comma-separated string or a list:
 
```django
{# only these fields #}
{% include "includes/form/field_group.html" with included_fields="reuse_dataset" %}
 
{# everything except these #}
{% include "includes/form/field_group.html" with excluded_fields="squarify,h_margin,v_margin" %}
```
 
`dataset_baseform.html` accepts `excluded_fields` and forwards it.

`add_to_list` and `remove_from_list` allows to extend lists already defined as variable:

[`shared/templates/demowebsite/dataset_baseform.html`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/shared/templates/demowebsite/dataset_baseform.html). About `dataset_baseform`, see [Dataset form documentation](https://github.com/Aikon-platform/aikon-demo/wiki/Dataset-form).
```django
{% include "includes/form/base.html" %}

{% include "includes/form/field_group.html" with included_fields="name,notify_email" %}

<div class="box has-background-light mt-5 dataset-form">
    <h3 class="title mb-2">{{ dataset_label|default:"Dataset" }}</h3>
    <span id="crop-help" class="help">Select either a dataset or crops.</span>
    {% include "includes/form/field_group.html" with included_fields="reuse_dataset" %} {# PUT reuse_dataset first #}
    {% include "includes/form/field_group.html" with included_fields=dataset_fields|remove_from_list:"reuse_dataset" %} {# add all other fields #}
</div>

{% include "includes/form/field_group.html" with excluded_fields=excluded_fields|add_to_list:dataset_fields|add_to_list:"name,notify_email" %}
```
 
---

## Custom start page
 
To customize a task start form, you can:
- extend `tasking/start.html`, 
- override `form_content`, 
- exclude the fields you render manually
 
[`similarity/templates/similarity/start.html`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/similarity/templates/similarity/start.html)
```django
{% extends "tasking/start.html" %}
 
{% block form_content %}
    {% include "demowebsite/dataset_baseform.html" with excluded_fields="squarify,h_margin,v_margin,metadata" %}
 
    <h4 class="mt-4 mb-2">Post-processing</h4>
    {% include "includes/form/form_field.html" with field=form.h_margin %}
    {% include "includes/form/form_field.html" with field=form.v_margin %}
{% endblock %}
 
{% block extra_js %}
    <script>/* if needed */</script>
{% endblock %}
```
---

## Custom CSS classes
 
To attach CSS classes to the html fields (for JS manipulation), pass an `extra-class` attr on the widget:
 
```python
feat_net = forms.ChoiceField(
    label="Feature Extraction Model",
    help_text="Select the model to use for feature extraction",
    widget=forms.Select(attrs={"extra-class": "preprocessing-field"}),
)
```

---

## Checklist for a new task app
 
1. Model: subclass `AbstractAPITaskOnDataset(...)` or `AbstractAPITaskOnCrops(...)`, implement `on_task_success`.
2. Form: subclass `AbstractTaskOnDatasetForm`, fill `instance.parameters` in `save()`.
3. Views: mixin with `@task_view_set`, set `model`, `form_class`, `task_name`, `app_name`, `task_data = "dataset"`.
4. Template (optional): `myapp/templates/myapp/start.html` extending `tasking/start.html` with custom `form_content`.
5. URLs: wire the generated views (`Mixin.Start`, `Mixin.Status`, …).
