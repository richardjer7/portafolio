# Transfer learning para clasificar flores

Notebook de la sesion 4 del Modulo 7. El objetivo es reutilizar EfficientNetB0 preentrenada en ImageNet como extractor de caracteristicas y entrenar una cabeza densa ligera para clasificar cinco especies de flores (`daisy`, `dandelion`, `roses`, `sunflowers`, `tulips`). El proyecto se centra en demostrar un flujo de trabajo de transfer learning eficiente con TensorFlow/Keras y en analizar los resultados obtenidos sobre el conjunto `flower_photos`.

## Dataset
- Fuente: conjunto `flower_photos` publicado en TensorFlow (licencia CC BY 2.0). Una copia se incluye en `flower_photos/` para uso offline.
- Clases: 5 carpetas balanceadas de forma aproximada (3670 imagenes en total).
- Split: `image_dataset_from_directory` crea train/validation con `validation_split=0.2`, `seed=1337`.
- Dimension de entrada: imagenes redimensionadas a `224x224` con 3 canales RGB.

## Pipeline y arquitectura
- Carga de datos: `tf.keras.utils.image_dataset_from_directory` con `batch_size=32`, `label_mode="int"`.
- Preprocesamiento: `preprocess_input` propio de EfficientNet (normaliza a rango esperado por la red).
- Modelo base: `EfficientNetB0` con pesos `imagenet`, `include_top=False`, congelada durante el entrenamiento inicial.
- Cabeza personalizada: `GlobalAveragePooling2D` -> `Dropout(0.4)` -> `Dense(64, relu)` -> `Dense(5, softmax)`.
- Optimizacion: `Adam`, `categorical_crossentropy`, 5 epocas sobre GPU (o CPU con mayor tiempo).

## Resultados (validacion, 734 imagenes)
- Accuracy: 0.93
- Macro F1: 0.93
- Matriz de confusion (filas = etiqueta verdadera):
  ```text
  [[113   1   0   3   2]  daisy
   [  3 177   0   3   0]  dandelion
   [  2   2 111   2   8]  roses
   [  1   6   0 139   1]  sunflowers
   [  0   0  10   5 145]] tulips
  ```
- Principales hallazgos:
  - Clases `daisy`, `dandelion` y `sunflowers` superan 0.93 de F1.
  - Las confusiones se concentran entre `roses` y `tulips`, clases visualmente similares.
  - El entrenamiento converge rapido (loss ~0.15 en train, ~0.19 en val) manteniendo la base congelada.

## Visualizaciones generadas
- Historicos de loss/accuracy para train y validation.
- Top-3 predicciones con probabilidades para una muestra representativa de cada clase.
- Reporte de clasificacion (precision, recall y F1) impreso en consola.

## Requisitos
- Python 3.10+
- Paquetes clave: `tensorflow`, `numpy`, `matplotlib`, `pandas` (para inspecciones), `scikit-learn` (metricas).
- Instalacion sugerida (desde la raiz del repositorio):
  ```bash
  python -m venv .venv
  .\.venv\Scripts\activate
  pip install tensorflow numpy pandas matplotlib scikit-learn ipykernel
  ```
- Registracion de kernel opcional: `python -m ipykernel install --user --name portafolio-ml`.

## Como ejecutar
1. Activar el entorno virtual e instalar dependencias (ver arriba).
2. Abrir Jupyter (`jupyter lab` o `jupyter notebook`).
3. Cargar `m7s4-actividad-entregable.ipynb` desde esta carpeta.
4. Ejecutar todas las celdas en orden. El dataset debe residir en `flower_photos/`. Si no esta, puede descargarse desde [https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz](https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz) y descomprimirse en la misma ubicacion.
5. Para reducir tiempos, se recomienda ejecutar sobre GPU (e.g. Google Colab) o aumentar `epochs` solo despues de verificar el flujo inicial.

## Posibles mejoras
1. Descongelar parcialmente las capas superiores de EfficientNet y realizar fine-tuning con tasa de aprendizaje reducida.
2. Incorporar `tf.keras.Sequential` de data augmentation (flip, rotation, zoom) para aumentar robustez sin ampliar el dataset.
3. Aplicar `label_smoothing` o focal loss si se busca mitigar errores en clases con menos soporte (`roses`, `tulips`).
4. Elevar la resolucion (`EfficientNetB1/B2`) si se dispone de mayor capacidad computacional.

## Estructura de la carpeta
```text
m7s4-actividad-transferlearning-flowers/
|-- flower_photos/            # dataset local (5 carpetas)
\-- m7s4-actividad-entregable.ipynb  # notebook principal con todo el flujo
```
