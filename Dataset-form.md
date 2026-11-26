# Dataset form and Svelte-to-Django form binding

In AIKON-demo, we use Django's forms and in some cases, Django forms are overwritten by Svelte components. This is a bit unothodox 
but allows more reactive forms.

This is particularly the case in the [Watermarks forms](https://aikon-demo.huma-num.fr/watermarks/start). Throughout the app, the form
to upload or select a dataset is always a Svelte component as well.

---

## General logic

This is our method to overwrite a Django form with a Svelte app

1. Normal Django forms are written. On validation, their data is sent to the app to trigger a new task.
2. Django forms are hidden. One way to do this is with CSS:
    ```css
    {
        visibility: collapse;
        height: 0;
        width: 0;
    }
    ```
3. A Svelte form inherits the Django form as a `$props`. When values are set on the Svelte form, we also set values on the Django form 
    using JavaScript.

---

## Dataset upload form

We have:
1. the base Django form, defined in [`shared/templates/includes/form/dataset_select_form.html`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/shared/templates/includes/form/dataset_select_form.html)
2. a Django wrapper, defined in [`shared/templates/demowebsite/dataset_baseform.html`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/shared/templates/demowebsite/dataset_baseform.html)
3. Django task specific forms, such as [`regions/templates/regions/start.html`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/regions/templates/regions/start.html)
4. the Svelte form overwriting `dataset_select_form.html`: [`interface/src/DatasetApp/DatasetComposeForm.svelte`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/interface/src/DatasetApp/components/DatasetComposeForm.svelte)

### 1. `dataset_select_form.html`: the Django form

The base form is a basic Django form. Note that:

- a context variable `use_svelte` allows to hide the Django form, instead using the Svelte component
- the CSS class `dataset-form-hidden` does the hiding.

```html
{% load shared_tags %}

<div class="dataset-form {% if use_svelte is True %}dataset-form-hidden{% endif %}">
    <h3 class="title mb-2">{{ dataset_label|default:"Dataset" }}</h3>
    <span id="crop-help" class="help">Select either a dataset or crops.</span>

    {% include "includes/form/field_group.html" with included_fields="reuse_dataset" %}

    <div class="columns">
        <div class="column">
            {% include "includes/form/field_group.html" with included_fields=dataset_fields|remove_from_list:"reuse_dataset" %}
        </div>

        {# an anchor to view the dataset after selecting it. only visible if "Reuse dataset" is true; disabled unless a dataset is selected. #}
        <div id="view-dataset-wrapper" class="column is-one-quarter is-flex is-flex-direction-row is-align-content-flex-end">
            <a id="view-dataset" class="button" style="margin-top: auto" disabled>
                <span class="iconify iconify--mdi" data-icon="mdi:eye"></span>
                View dataset
            </a>
        </div>
    </div>
</div>
```

**Dev tip**: remove the class `.dataset-form-hidden` to see the Django form alongside the Svelte form.

### 2. `dataset_baseform.html`: wrapper binding Django and Svelte forms

This component binds the Django `dataset_select_form.html` to the Svelte `DatasetComposeForm.svelte`. **This is the component that must always be 
used in other forms** (don't use `dataset_select_form.html` directly).

`use_svelte` is a context variable that allows to hide the Django form and use the Svelte component instead. If `use_svelte is True`,
- the mountpoint of the Svelte component is defined: `div#dataset-compose-form-root`
- a JS component is added. This mounts the `DatasetComposeForm.svelte` component with the proper props.

If `use_svelte is False`, the Svelte form is not mounted, and the Django form is used instead.

```html
<div class="box has-background-light mt-5">
    {% if use_svelte is True %}
        <div id="dataset-compose-form-root"></div>
    {% endif %}

    {% include "includes/form/dataset_select_form.html" %}
</div>

<!-- NOTE: using extra_js here would break the JS-->
{% if use_svelte is True %}
    <script>
        document.addEventListener("DOMContentLoaded", function () {
            const sourceForm = document.querySelector(".dataset-form");
            const targetRoot = document.querySelector("#dataset-compose-form-root");
            DemoTools.initDatasetComposeForm(targetRoot, sourceForm, true);
        })
    </script>
{% endif %}
```

### 3. Usage by AIKON-demo tasks

If we take the example of the `regions` [`start.html`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/regions/templates/regions/start.html), we see that:
- we directly include `dataset_baseform.html`, defined in `2.`
- we set `use_svelte=True` to display the Svelte component instead of the Django form.

```html
{% extends "tasking/start.html" %}

{% block form_content %}
    {% include "demowebsite/dataset_baseform.html" with use_svelte=True excluded_fields="squarify,h_margin,v_margin,metadata" %}

    <!-- the rest of the form ... -->
{% endblock %}
```

### 4. `DatasetComposeForm.svelte`: the Svelte form

The Svelte form is fairly complex. See its full code [here](https://github.com/Aikon-platform/aikon-demo/blob/main/front/interface/src/DatasetApp/components/DatasetComposeForm.svelte).

In short:
- it provides HTML form inputs
- new values are set on the HTML inputs,
  - values on the Django forms are set using vanilla JavaScript (the Django form is still mounted in the DOM, so it can be modified in JS)
  - URL-binding is done (the URL's parameters are updated depending on the form values)
- on mount, for each relevant input, values are read from URL parameters and used to set HTML input values. 
