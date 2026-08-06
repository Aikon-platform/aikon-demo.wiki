# Watermarks: URL-to-form binding

In the `Start a new Watermarks pipeline` ([URL](https://aikon-demo.enpc.fr/watermarks/start)), the forms can be submitted through URL parameters.

---
---

## USER DOCUMENTATION

---

### Introductory notes

-  **avoid using quotes** in URL search params: `url_param=value` is not the same as `url_param="value"`. Generally, usage of quotes is handled, but not always

---

### Examples

Find watermarks in document [https://aikon.enpc.fr/aikon/iiif/wit135_pdf168/manifest.json](https://aikon.enpc.fr/aikon/iiif/wit135_pdf168/manifest.json) using Watermark index `Briquet 16K` (note that a watermark index named "Briquet 16K" must exist in your AIKON-demo instance):

```
/watermarks/start?analysis_type=query&dataset_type=iiif&iiif_data=https://aikon.enpc.fr/aikon/iiif/wit135_pdf168/manifest.json&dataset_reuse=false&needs_regions=true&watermark_index=Briquet+16k
```

Create a new index from [https://aikon.enpc.fr/aikon/iiif/wit136_pdf169/manifest.json](https://aikon.enpc.fr/aikon/iiif/wit136_pdf169/manifest.json):

```
http://localhost:8001/watermarks/start?analysis_type=indexing&dataset_type=iiif&dataset_reuse=false&iiif_data=https://aikon.enpc.fr/aikon/iiif/wit136_pdf169/manifest.json&needs_regions=sketches
```

---

### What do you want to do ?

Defines the type of Watermark task to run.

- Svelte component: `WatermarksForm.svelte`
- param name: `analysis_type` 
- param values: `query | indexing | similarity`
- default: `""`

This form determines which fields will be displayed next.

![form1](./includes/form1.png)

---

### What index do you want to query

Used in image queries (compare a dataset against existing watermark indexes).

Allows to select the index to use in the query.

- Svelte component: `IndexSelect.svelte`
- param name: `watermark_index`
- param value: the name of one of the existing watermark indexes (i.e., "Briquet+16k" in the picture below).
- default: `""`

![form2](./includes/form2.png)

---

### What is your dataset ?

Defines the dataset to use in your task. Accessible if `analysis_type=indexing|similarity`

- Svelte component: `DatasetComposeForm.svelte`

#### Reuse existing dataset ?

Reuse a dataset that exists on AIKON-demo instead of creating a new one

- param name: `dataset_reuse`
- param value: `true | false`
- default: `false`

#### Select dataset type

If creating a new dataset, the type of dataset to upload.

- param name: `dataset_type`
- param values: `pdf | iiif | zip | images`
- default: `pdf`

#### IIIF URLs

Define URLs for the IIIF manifests from which to create datasets. 

Note that for other dataset types (PDF, ZIP, images), values cannot be defined from URLs.

- Svelte component: `IIIFURLListInput.svelte`
- param name: `iiif_data`
- param values: comma-separated URLs: `http://url1,http://url2`.
    - URLs **must** start with `http://` or `https://`. 
    - URLs **must** point to dereferencable IIIF manifests
    - separate multiple URLs with a comma (`,`) and no spaces
    - avoid quotes as always

![form3](./includes/form3.png)

---

### What kind of images are in the dataset ?

Define type of images so that they can be processed correctly. 

- Svelte component: `NeedRegionsToggle.svelte`
- param name: `needs_regions`
- param values: `true | false | sketches`
- default: `true`

![form4](./includes/form4.png)

---
---

## TECHNICAL DOCUMENTATION

URL-to-form binding is done in the form components themselves. It changes slightly from one component to another depending on how state is managed in each component.

Here is the general implementation logic.

---

### URL, Svelte, Django 

URL-binding requires to synchronize the following:

- **Svelte component**: the UI visible by the user, in which they input form data
- **Django form**: hidden from the user, it is synchronized with the Svelte form: when a user inputs a value in the Svelte form, the Django form is modified by Svelte.
- **URL querystring**. The URL querystring is 
    - updated when a user modifies a form value
    - used on mount to define default form values.

Django side data validation is done in  `taskng/forms/AbstractTaskOnDatasetForm.check_dataset()`.

Below, we present the **Svelte-side implementation of URL-to-form binding**.

---

### 0. Data lifecycle overview

Before getting into implementation details, here is how form state evolves:

1. **page is loaded** (`onMount` hook) => 
    - read data from the URL. Optionnally, validate it. \
    - use it to define form values.
2. **form values are changed** => 
    - update form state 
    - update URL with new values

---

### 1. Generic functions

In [`front/interface/src/shared/utils.ts`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/interface/src/shared/utils.ts), we define generic functions.

#### `updateUrlSearchParams`: write parameters to URL

```js
export function updateUrlSearchParams(validateValueFunc: Function|undefined, paramName: string, paramValue: any): any {
    // unquote so that url-to-form binding works with and without quoptes
    paramValue = unquote(paramValue);
    // don't JSON-stringify strings: JSON-stringifying a string will add ""
    // around it which will mess up url-to-form binding
    paramValue =  isArray(paramValue) || isObject(paramValue)
        ? JSON.stringify(paramValue)
        : paramValue;

    if (validateValueFunc) {
        paramValue = validateValueFunc(paramValue);
    }

    const url = new URL(window.location.href);
    url.searchParams.set(paramName, paramValue);
    window.history.pushState(null, '', url.toString());
    return paramValue
}
```

This function:
- validates the inputted value `paramValue` based on a validator function `validateValueFunc`. 
- if valid, updates the URL with the new value, without triggering a page reload
- otherwise, the URL is updated with a default.

#### Validator functions

**Form values are usually constrained**: they must have a specific datatype or belong to a list of predefined values. For this, in `shared/utils.ts`, we define generic **validator functions**.

These functions are abstract, and they are **implemented by form components** to fit the values expected by different form fields.

**For lists of predefined values**, `enforceValue` is used. It takes an array of allowed values and a default, and if the new value `currentValue` is invalid, returns the default instead.

```js
/** abstract function generating validators: if `currentValue` is not in `allowedValues`, return `defaultValue` */
export function enforceValue(allowedValues:TPrimitive[], defaultValue:TPrimitive = ""): Function {
    return (currentValue:TPrimitive): TPrimitive => {
        currentValue = unquote(currentValue);

        return allowedValues.includes(currentValue)
            ? currentValue
            : defaultValue;
    }
}
```

---

### 2. Define basic logic in form components

For everything below, we take the example of [`IIIFURLListInput.svelte`](https://github.com/Aikon-platform/aikon-demo/blob/main/front/interface/src/WatermarksApp/components/IIIFURLListInput.svelte).

#### Field value state is stored by:

```js
// `field` is the Django form field
// `field.value` is the value that will be accessible by Django 
// `value` is the Svelte-side value
// => we need to snc `field.value` with `value`
interface Props {
    field: HTMLTextAreaElement;
    value?: string[][];
}

let { field, value = $bindable([]) }: Props = $props();
```

#### Define URL parameter name

```js
const paramName = "iiif_data";
```

#### We define functions to read/write from/to URLs.

Update Svelte state and Django form from field values:

```js
function readFromUrlParam() {
    const sp = (new URL(window.location.href)).searchParams;
    // 1. parse URLs in seach params
    const urlIiifUris = unstringifyIiifData(sp.get(paramName) || "");
    // 2. concat items here with `value`
    const newValue = value.concat(urlIiifUris);
    // 3. update state
    updateValue(newValue);
}
```

Update URL value from Svelte state. Note that this implements `updateUrlSearchParams` with no validator.
If you wanted to use a validator, you should have a function that implements `enforceValue` or a similar function.

```js
/** update URL param `iiif_data` with new URLs. */
const updateUrlIiifData = (iiifData: string[][]): Function => {
    // stringify `iiifData` (extract urls, remove non-urls, join urls by ",")
    const iiifDataStr = stringifyIiifData(iiifData);
    return updateUrlSearchParams(
        undefined,
        paramName,
        iiifDataStr
    )
}
```

Finally, we have a function that updates Svelte state, Django forms and URL values at once:

```js
const updateValue = (newValue: string[][]) => {
    value = newValue;
    updateFieldValue(value);
    updateUrlIiifData(value);
}
```

---

### 3. Lifecycle

#### `onMount`

`onMount` defines what happens when the component is first instanciated, at page load, It is here that we read values from URL.

```js
onMount(() => {
    value = JSON.parse(field.value);
    readFromUrlParam();
});
```
#### Lifecycle hooks

Lifecycle hooks sync user-inputted changes to Svelte forms with Django fields and URL values. These hooks are bound to the templat and happen when a value is added pasted, changed or deleted.

```js
// fired when a new item is added
// NOTE that `value` MUST be redefined for the actual update cycle to work. if we just modify `value`, Svelte will not track change and reactivity will be broken
function onKeydown(e: KeyboardEvent) {
    if (e.key == "Enter") {
        e.preventDefault();
        if ((e.currentTarget as HTMLInputElement).value != "") {
            const newValue = value.concat([[ (e.currentTarget as HTMLInputElement).value.trim() ]])
            updateValue(newValue);
        }
        (e.currentTarget as HTMLInputElement).value = "";
    }
}
```

---

### Notes

This implementation is highly dependent on how state is handled in each Svelte component, which can change quite a bit from one component to the other. 
To generalize URL-to-form binding, **we should switch to Svelte stores and define abstract store objects** which function as follows:

- have serialization/deserialization formats, from Svelte values to URL and vice versa
- have a uniform lifecycle. I.e: on mount, load read values from URL params ; otherwise, use defaults ; when the Svelte state changes, auto-update the URL (basically what is aldready done, but more uniform and strict)
- handle in 1 object the synchronization of Svelte components, Django forms and URL parameters.
