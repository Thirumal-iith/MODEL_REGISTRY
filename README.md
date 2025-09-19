
# 🗂️ MODEL_REGISTRY – Kubeflow Component for Model Registration

This repository provides a **generalized Model Registry Kubeflow component** that allows you to register models from multiple sources, including:

- 📂 **Local paths**
- 🌐 **Public/Private URLs**
- ☁️ **MinIO/S3 buckets**
- 🤗 **Hugging Face repositories**

The component has been tested and deployed in **Kubeflow Pipelines**, where it stores model versions, accuracy metadata, artifacts, and descriptive information. It is designed to standardize model registration and enable model governance across different environments.

---

## 🚀 Features

- Register models from **local, S3, MinIO, or Hugging Face**
- Automatically infer model formats (`onnx`, `pytorch`, `sklearn`, `keras`, etc.)
- Store and version models inside the registry
- Track **metadata, author, accuracy, and additional info**
- Output **artifacts + metadata JSON** for downstream pipeline steps
- Deployable as a **Kubeflow pipeline component**

---

## 📦 Component Specification

### Inputs
| Name          | Type   | Description |
|---------------|--------|-------------|
| `model_name`  | String | Unique name of the model |
| `uri_or_repo` | String | Path/URI (local, S3, MinIO) or Hugging Face repo ID |
| `user_token`  | String | Token for authentication |
| `author`      | String | (Optional) Model author name |
| `storage_key` | String | (Optional) Storage key for S3/MinIO |
| `model_format`| String | (Optional) Explicit model format (default: auto-inferred) |
| `description` | String | (Optional) Model description (default: "No description provided") |
| `version`     | String | (Optional) Version number (default: `"1"`) |
| `metadata`    | String | (Optional) JSON string for metadata (default: `{}`) |

### Outputs
| Name              | Type   | Description |
|-------------------|--------|-------------|
| `model`           | String | Registered model name |
| `model_version`   | String | Registered version number |
| `model_artifacts` | String | JSON file containing registered artifacts |

---

## 🛠️ Example Usage in Kubeflow Pipeline

```python
import kfp
from kfp.dsl import pipeline

@pipeline(name="Model Registry Pipeline")
def register_model_pipeline():
    register_op = kfp.components.load_component_from_file("register_model.yaml")

    register_op(
        model_name="fraud_detection_gnn",
        uri_or_repo="s3://models/fraud_detection_gnn.pt",
        user_token="my-secret-token",
        author="Thirumal",
        description="Fraud detection GNN model",
        version="2",
        metadata='{"accuracy": "91.2%", "dataset": "Elliptic"}'
    )
```
## 🔑 Authentication
``` bash
Kubeflow service: Uses http://model-registry-service.kubeflow.svc.cluster.local

Token required: user_token must be provided

S3/MinIO: Requires storage_key
```
## 📊 Outputs Example

After a successful run, the component will produce:
```bash
{
  "model": "fraud_detection_gnn",
  "model_version": "2",
  "model_artifacts": [
    "s3://models/fraud_detection_gnn/v2/model.pt",
    "s3://models/fraud_detection_gnn/v2/metadata.json"
  ]
}
```
## 🌍 Deployment Notes

Deploy this as a Kubeflow component inside your ML pipelines.

Outputs can be passed to downstream steps for:

Model serving

Evaluation

Monitoring

Re-training pipelines

Works with public/private hosting, so you can expose the registry API externally if needed.
