# YOLOv5 Custom Training

Entrenamiento de un detector YOLOv5 con un dataset propio: preparación de datos, entrenamiento, evaluación e inferencia.

## Flujo

1. Instalación de YOLOv5 y sus dependencias.
2. Ensamblado del dataset (formato YOLO, exportado desde Roboflow).
3. Entrenamiento con pesos preentrenados.
4. Evaluación de métricas y visualización de detecciones.

## Uso

```bash
pip install -r requirements.txt
jupyter lab yolov5-custom-training.ipynb
```

El notebook clona el repositorio oficial de YOLOv5 y descarga el dataset con `roboflow`. Define tu API key de Roboflow en el entorno (`ROBOFLOW_API_KEY`), no en el notebook.

## Limitaciones

- El dataset y los pesos no se versionan.
- Los resultados dependen de la GPU y de la versión de YOLOv5.
- No hay comparación sistemática con otros detectores.
