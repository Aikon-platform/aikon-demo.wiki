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
