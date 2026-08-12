# Huong Dan Chay Project NhanDangBenhLaCaChua

Project nay gom 2 phan:

```text
backend/   FastAPI + ONNX Runtime
frontend/  ReactJS + Vite
```

Model khong can dat trong GitHub neu ban da upload len Hugging Face. Backend se tai model tu URL trong environment variables.

## 1. Cac Model Can Co

Can 5 file model:

```text
resnet50_tomato_leaf_gate.onnx
resnet50_tomato_leaf_gate.onnx.data
model_detect_plant_leaf.onnx
resnet50_tomato.onnx
resnet50_tomato.onnx.data
```

Neu de tren Hugging Face, link phai dung dang `resolve/main`, vi du:

```text
https://huggingface.co/nonametd/disease_leaf_tomato/resolve/main/resnet50_tomato.onnx
```

Khong dung link `blob/main`.

## 2. Chay Backend Local

Mo terminal tai thu muc goc project:

```powershell
cd E:\NhanDangBenhLaCaChua
```

Chuyen vao backend:

```powershell
cd backend
```

Cai thu vien:

```powershell
pip install -r requirements.txt
```

Neu model dang nam local trong cac folder:

```text
model_classify_leaf_domain/
model_detect_leaf_tomato/
model_classify_disease_tomato/
```

thi co the chay ngay:

```powershell
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Kiem tra backend:

```text
http://localhost:8000/health
```

## 3. Chay Backend Local Bang Model Tren Hugging Face

Neu muon backend tai model tu Hugging Face, set env truoc khi chay:

```powershell
$env:GATE_MODEL_URL="https://huggingface.co/nonametd/disease_leaf_tomato/resolve/main/resnet50_tomato_leaf_gate.onnx"
$env:GATE_MODEL_DATA_URL="https://huggingface.co/nonametd/disease_leaf_tomato/resolve/main/resnet50_tomato_leaf_gate.onnx.data"
$env:DETECT_MODEL_URL="https://huggingface.co/nonametd/disease_leaf_tomato/resolve/main/model_detect_plant_leaf.onnx"
$env:DISEASE_MODEL_URL="https://huggingface.co/nonametd/disease_leaf_tomato/resolve/main/resnet50_tomato.onnx"
$env:DISEASE_MODEL_DATA_URL="https://huggingface.co/nonametd/disease_leaf_tomato/resolve/main/resnet50_tomato.onnx.data"
```

Sau do chay:

```powershell
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Lan dau tien goi `/health` hoac `/predict`, backend se tai model ve cache.

## 4. Chay Frontend React Local

Mo terminal khac tai thu muc goc project:

```powershell
cd E:\NhanDangBenhLaCaChua\frontend
```

Cai package:

```powershell
npm install
```

Tro frontend ve backend local:

```powershell
$env:VITE_BACKEND_URL="http://localhost:8000"
```

Chay React:

```powershell
npm run dev
```

Mo trinh duyet theo URL Vite hien ra, thuong la:

```text
http://localhost:5173
```

## 5. Test API Bang Command Line

Khi backend dang chay:

```powershell
python predict_tomato_pipeline.py --image path\to\image.jpg --backend-url http://localhost:8000
```

Neu muon in them probability:

```powershell
python predict_tomato_pipeline.py --image path\to\image.jpg --backend-url http://localhost:8000 --include-probabilities
```

## 6. Deploy Len Render

Project da co file:

```text
render.yaml
```

Len Render:

```text
New + -> Blueprint
```

Chon GitHub repo cua project. Render se tao 2 service:

```text
tomato-onnx-backend
tomato-onnx-frontend
```

## 7. Dien Environment Variables Tren Render

Trong service `tomato-onnx-backend`, dien du 5 bien:

```ini
GATE_MODEL_URL=https://huggingface.co/nonametd/disease_leaf_tomato/resolve/main/resnet50_tomato_leaf_gate.onnx
GATE_MODEL_DATA_URL=https://huggingface.co/nonametd/disease_leaf_tomato/resolve/main/resnet50_tomato_leaf_gate.onnx.data
DETECT_MODEL_URL=https://huggingface.co/nonametd/disease_leaf_tomato/resolve/main/model_detect_plant_leaf.onnx
DISEASE_MODEL_URL=https://huggingface.co/nonametd/disease_leaf_tomato/resolve/main/resnet50_tomato.onnx
DISEASE_MODEL_DATA_URL=https://huggingface.co/nonametd/disease_leaf_tomato/resolve/main/resnet50_tomato.onnx.data
```

Frontend se tu nhan bien:

```text
VITE_BACKEND_URL
```

tu URL public cua backend thong qua `render.yaml`.

## 8. Kiem Tra Sau Khi Deploy

Kiem tra backend:

```text
https://tomato-onnx-backend.onrender.com/health
```

Neu thanh cong se thay:

```json
{
  "status": "ok",
  "models": {
    "gate": true,
    "gate_data": true,
    "detector": true,
    "disease": true,
    "disease_data": true
  }
}
```

Sau do mo frontend:

```text
https://tomato-onnx-frontend.onrender.com
```

Upload anh va bam `Predict`.

## 9. Loi Thuong Gap

Neu backend bao thieu model, kiem tra lai 5 URL Hugging Face trong Render.

Neu URL dang co `blob/main`, doi thanh `resolve/main`.

Neu request dau tien lau, do backend dang tai model tu Hugging Face. Cho mot luc roi refresh `/health`.

Neu frontend goi API bi loi, kiem tra `VITE_BACKEND_URL` da tro dung backend Render chua.

Neu push GitHub loi LFS, model lon nen de tren Hugging Face, khong push len GitHub.
