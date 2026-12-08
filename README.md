# BD_PROYECT

Repositorio paraguas con dos proyectos de visión por computador. Cada uno tiene su propio README, requisitos y notebook:

| Proyecto | Qué resuelve | Carpeta |
|---|---|---|
| **Invoice to LaTeX** | OCR de facturas en imagen y generación de un documento LaTeX | [`projects/invoice-to-latex/`](projects/invoice-to-latex/) |
| **YOLOv5 Custom Training** | Entrenamiento de un detector YOLOv5 con un dataset propio | [`projects/yolov5-training/`](projects/yolov5-training/) |

## Por qué están juntos

Originalmente ambos experimentos compartían repositorio. Se han separado en carpetas independientes para que cada uno tenga su contexto, sus dependencias y su documentación. Si alguno crece, se puede extraer a un repositorio propio sin arrastrar el otro.

## Estructura

```
├── projects/
│   ├── invoice-to-latex/
│   │   ├── Invoice_to_tex.ipynb
│   │   ├── README.md
│   │   └── requirements.txt
│   └── yolov5-training/
│       ├── yolov5-custom-training.ipynb
│       ├── README.md
│       └── requirements.txt
├── .github/dependabot.yml
├── .gitignore
├── LICENSE
└── README.md
```

## Uso

Cada proyecto se instala y se ejecuta por separado. Consulta su README:

- [Invoice to LaTeX](projects/invoice-to-latex/README.md)
- [YOLOv5 Custom Training](projects/yolov5-training/README.md)

## Notas

- Los notebooks están sin outputs para que el repositorio sea ligero.
- Los datos, pesos y resultados no se versionan.
- La rama por defecto sigue siendo `master`; se puede renombrar a `main` desde los ajustes del repositorio.

## Licencia

MIT. Ver [`LICENSE`](LICENSE).
