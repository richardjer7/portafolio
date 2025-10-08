# Interpretabilidad de modelos de riesgo cardiaco

## Descripcion
- Trabajo practico del Modulo 9 (Evaluacion Modular) enfocado en explicar un modelo de clasificacion binaria sobre el conjunto Heart Failure Prediction.
- El cuaderno `m9-evalmod-entregable.ipynb` entrena un `RandomForestClassifier` y aplica LIME y SHAP para generar explicaciones locales y globales.

## Contenido del repositorio
- `m9-evalmod-entregable.ipynb`: cuaderno principal con exploracion, modelado, interpretabilidad y reflexiones eticas.

## Dataset
- Fuente publica: [Heart Failure Prediction Dataset](https://raw.githubusercontent.com/jbrun0r/predicting-heart-disease/main/heart.csv).
- El cuaderno descarga el CSV directamente desde GitHub; si no hay conexion conviene guardar una copia en `data/heart.csv` y ajustar la ruta.

## Requisitos
- Python 3.9 o superior.
- Bibliotecas principales: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `shap`, `lime`, `ipykernel`.

### Instalacion rapida
```bash
python -m venv .venv
. .venv/Scripts/activate  # En Windows
pip install pandas numpy matplotlib seaborn scikit-learn shap lime ipykernel
python -m ipykernel install --user --name m9-evalmod
```

## Ejecucion del cuaderno
1. Activar el entorno virtual anterior.
2. Lanzar Jupyter: `jupyter lab` o `jupyter notebook`.
3. Abrir `m9-evalmod-entregable.ipynb`.
4. Ejecutar las celdas en orden; los graficos y tablas se muestran dentro del cuaderno.

## Secciones destacadas
- **Exploracion inicial**: inspeccion de valores nulos y distribuciones por sexo y edad.
- **Entrenamiento**: division train/test sin fuga de datos, reinicio de indices y ajuste de un RandomForest.
- **Evaluacion**: reporte de clasificacion (precision clase negativa 0.95, recall clase positiva 0.97) y matriz de confusion.
- **Interpretabilidad SHAP**: analisis de contribuciones globales y cascadas locales para tres pacientes seleccionados por indice posicional.
- **Interpretabilidad LIME**: explicaciones tabulares locales para los mismos pacientes.
- **Sesion etica**: discusion breve sobre variables sensibles (sexo) y mitigacion de sesgos.

## Observaciones y mejoras rapidas
- Limpiar las salidas pesadas (imagenes SHAP, HTML LIME) antes de subir el cuaderno para reducir de ~5 MB el peso del archivo.
- Guardar el notebook en UTF-8 para evitar caracteres extranos en los textos descriptivos.
- Incorporar metricas adicionales (ROC AUC, curva ROC) y cortes por variables sensibles para evaluar equilibrio entre precision y justicia.
- Explorar busqueda de hiperparametros o modelos alternativos (por ejemplo XGBoost) para comparar desempeno y explicabilidad.

## Licencia
- No se especifica una licencia; agregar una si se distribuye fuera del ambito academico.
