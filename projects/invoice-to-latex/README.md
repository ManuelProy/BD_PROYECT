# Invoice to LaTeX

Pipeline de OCR para convertir una factura en imagen en una tabla de líneas y, después, en un documento LaTeX.

## Flujo

1. Detección de cajas de texto con OpenCV.
2. Reconocimiento de texto con Tesseract.
3. Identificación de líneas de factura e importe total.
4. Generación del `.tex` con los datos extraídos.

## Uso

```bash
pip install -r requirements.txt
sudo apt-get install -y tesseract-ocr tesseract-ocr-spa
jupyter lab Invoice_to_tex.ipynb
```

Coloca la imagen de la factura en `data/` (no versionado) y ajusta la ruta en la primera celda.

## Limitaciones

- Pensado para facturas con una plantilla concreta.
- La calidad del OCR depende de la resolución y el contraste.
- No incluye validación contable del total.
