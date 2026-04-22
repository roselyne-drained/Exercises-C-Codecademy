# Sign Meet (MVP)

Proyecto base para crear un sitio tipo Google Meet con traducción de lenguaje de señas usando Python.

> Este primer paso crea un **MVP funcional** del flujo webcam -> backend -> texto.  
> Aún **no** incluye entrenamiento real con WLASL (se deja lista la arquitectura para conectarlo después).

## Estructura

```text
sign-meet/
  backend/
    app/
      main.py
      recognizer.py
    requirements.txt
  frontend/
    index.html
```

## 1) Backend (FastAPI + WebSocket)

### Requisitos

- Python 3.10+

### Instalación

```bash
cd sign-meet/backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Ejecutar API

```bash
uvicorn app.main:app --reload
```

Health check:

```bash
curl http://localhost:8000/health
```

## 2) Frontend (HTML simple)

En otra terminal:

```bash
cd sign-meet/frontend
python -m http.server 5500
```

Abrir en navegador:

- `http://localhost:5500`

La página toma la webcam y envía 1 frame/seg a `ws://localhost:8000/ws/infer`.

## Roadmap siguiente

1. Reemplazar el reconocedor heurístico por pipeline real de keypoints + modelo (LSTM/Transformer) entrenado con WLASL.
2. Añadir autenticación y salas.
3. Integrar videollamada WebRTC y subtítulos en tiempo real.
4. Agregar almacenamiento opcional de métricas sin guardar video crudo por privacidad.
