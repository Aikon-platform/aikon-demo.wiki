# Datasets

### 1. `front.tasking.forms`: on AbstractTaskOnDatasetForm or AbstractTaskOnCropsForm submission

Uploaded zip and pdf are saved inside [`data/datasets`](https://github.com/Aikon-platform/discover-demo/blob/main/front/datasets/models.py#L24)
```python
path_datasets = PathAndRename("datasets/")
```

### 2. `front.tasking.views`: Success of the TaskStartView (task form view)

The model method `start_task()` corresponding to the triggered task is called before redirection
```python
class TaskStartView(LoginRequiredIfConfProtectedMixin, TaskMixin, CreateView):
    template_name = "tasking/start.html"
    ...

    def get_success_url(self):
        # Start task
        self.object.start_task()

        return self.object.get_absolute_url()
```

### 3. `front.tasking.forms`: request to the API

```python
def start_task(self, endpoint: str = "start"):
    """
    Start the task
    """
    data = {
        "experiment_id": str(self.id),
        "notify_url": self.get_notify_url(),
        **self.get_task_kwargs(),
    }
    try:
        api_query = requests.post(
            f"{self.api_endpoint_prefix}/{endpoint}",
            json=data,
            files=self.get_task_files(),
        )
    except (ConnectionError, RequestException):
        ...

    try:
        api_result = api_query.json()
        self.api_tracking_id = api_result["tracking_id"]
    except Exception as e:
        ...

    self.save()
```

### 4. `front.dataset.models`: getting list url of dataset documents files

AbstractTaskOnDataset.get_task_kwargs() returns formatted list of document using `dataset.documents_for_api()`
```python
class Dataset(AbstractDataset):
    ...
    def documents_for_api(self) -> List[Dict]:
        return [doc.to_dict() for doc in self.documents]

class Document:
    ...
    def to_dict(self) -> Dict:
        return {
            "type": self.dtype,
            "src": str(self.src), # url of the document to be downloaded by the api
            "uid": str(self.uid),
        }
```

### 5. [Reception by the API](https://github.com/Aikon-platform/discover-api/wiki#dataset)

### 6. Results reception

The front receives a request from the API to one it the module `TaskWatcherView`, that calls the `receive_notification(data)` method from the task model

```python
        def receive_notification(self, data: dict):
            """
            Called by the API when tasks events happen (@notifying)
            """
            event = data["event"]
            if event == "STARTED":
                self.status = "PROGRESS"
                self.save()
                return
            elif event == "SUCCESS":
                self.on_task_success(data)
            elif event == "ERROR":
                self.on_task_error(data)
```

### 7. `front.<task_module>.models` dataset handling within `on_task_success`

```python
dataset_url = output.get("dataset_url")
if dataset_url:
    self.dataset.api_url = dataset_url
    self.dataset.save()
```

### 8. `front.datasets.models` crop images (optional) with `apply_cropping`: once `Dataset.get_images()` is called, images are downloaded from the API

```python
    def get_images(self) -> List[Document]:
        """
        Check if images have been extracted, download and extract if needed
        """
        if not self._images:
            self.download_and_extract()
            self._images = [im for doc in self.documents for im in doc.images]
        return self._images
```

`download_from_api` is called by `download_and_extract`
```python
    def download_from_api(self, doc_to_extract=None) -> None:
        if len(doc_to_extract) == 0:
            return

        api_info = requests.get(self.api_url).json()

        for doc in api_info["documents"]:
            if doc["uid"] not in doc_to_extract:
                continue
            doc_to_extract[doc["uid"]].extract_from_zip(doc["download"])
            del doc_to_extract[doc["uid"]]

        if doc_to_extract:
            print(f"Could not extract {doc_to_extract.keys()}")
```
