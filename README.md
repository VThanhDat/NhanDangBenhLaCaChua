# Tomato Leaf Disease ONNX Deploy

Project da duoc tach thanh `backend/` va `frontend/` de deploy len Render.

## Architecture

```text
frontend/  React + Vite static site
backend/   FastAPI + ONNX Runtime API
models/    Lay tu Hugging Face qua environment variables
```

Backend khong dung `torch`, `torchvision`, hoac `ultralytics` khi deploy. Tat ca inference dung `.onnx`.

## Backend Model Environment Variables

Tren Render, them cac bien moi truong nay cho service `tomato-onnx-backend`:

```text
GATE_MODEL_URL
GATE_MODEL_DATA_URL
DETECT_MODEL_URL
DISEASE_MODEL_URL
DISEASE_MODEL_DATA_URL
```

Vi du URL Hugging Face thuong co dang:

```text
https://huggingface.co/<user>/<repo>/resolve/main/resnet50_tomato_leaf_gate.onnx
https://huggingface.co/<user>/<repo>/resolve/main/resnet50_tomato_leaf_gate.onnx.data
```

Khong dung link `blob/main` trong Render env. Neu Hugging Face hien link nhu:

```text
https://huggingface.co/nonametd/disease_leaf_tomato/blob/main/model_detect_plant_leaf.onnx
```

thi doi thanh link tai truc tiep:

```text
https://huggingface.co/nonametd/disease_leaf_tomato/resolve/main/model_detect_plant_leaf.onnx
```

Hai model ResNet cua ban can ca file `.onnx` va `.onnx.data`:

```text
resnet50_tomato_leaf_gate.onnx
resnet50_tomato_leaf_gate.onnx.data
resnet50_tomato.onnx
resnet50_tomato.onnx.data
```

YOLO chi can:

```text
model_detect_plant_leaf.onnx
```

Neu chay local va cac file model van nam trong project, backend tu dong dung file local.

## Run Locally

Backend:

```powershell
cd backend
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Frontend:

```powershell
cd frontend
npm install
$env:VITE_BACKEND_URL="http://localhost:8000"
npm run dev
```

## Render Deploy

Dung file `render.yaml` o root repo. Blueprint tao:

- `tomato-onnx-backend`: FastAPI web service
- `tomato-onnx-frontend`: React static site

Frontend tu nhan `VITE_BACKEND_URL` tu URL public cua backend.

## API

```text
GET /health
POST /predict
```

`POST /predict` dung `multipart/form-data`:

```text
file
gate_threshold
detect_conf
detect_iou
max_detections
include_probabilities
```
