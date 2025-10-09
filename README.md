# Portafolio de proyectos ML

Coleccion personal de notebooks y materiales sobre modelos de riesgo, interpretabilidad y analisis exploratorio. Cada carpeta contiene un proyecto autocontenido con sus datos de referencia, notebook principal y notas de ejecucion.

## Mapa rapido
| # | Carpeta | Enfoque | Notebook |
| - | ------- | ------- | -------- |
| 1 | `m9-evalmod-modelo-riesgo-cardiaco/` | Interpretabilidad de un Random Forest sobre riesgo cardiaco | `m9-evalmod-riesgo-cardiaco.ipynb` |
| 2 | `m6s3-actividad-modelo-riesgo-crediticio/` | Analisis de Componentes Principales (PCA) para scoring bancario | `m6s3-actividad-modelo-riesgo-crediticio.ipynb` |
| - | `docs/` | Sitio estatico con version web del portafolio | `index.html` |

## Proyectos destacados
### 1. Modelo de riesgo cardiaco (Modulo 9)
- Ubicacion: `m9-evalmod-modelo-riesgo-cardiaco/`
- Objetivo: entrenar un `RandomForestClassifier` sobre el dataset Heart Failure Prediction y explicar sus predicciones.
- Tecnicas: interpretabilidad global (SHAP beeswarm, feature importance) y local (SHAP waterfall, LIME tabular), evaluacion con matriz de confusion y reporte de clasificacion.
- Dataset: CSV publico alojado en GitHub (`heart.csv`), cargado directamente desde el notebook.
- Mas detalles en `m9-evalmod-modelo-riesgo-cardiaco/README.md`.

### 2. Actividad modelo de riesgo crediticio (Modulo 6 - Sesion 3)
- Ubicacion: `m6s3-actividad-modelo-riesgo-crediticio/`
- Objetivo: reducir 8 variables socioeconomicas de solicitantes de credito usando PCA y analizar la varianza retenida.
- Entregables: notebook con scree plot, proyeccion 2D/3D, loading plot e interpretacion de componentes (PC1 como estabilidad, PC2 como endeudamiento vs educacion).
- Datos: `BankData.csv` (incluido en la carpeta).

## Como ejecutar los notebooks
1. Crear entorno virtual:
   ```bash
   python -m venv .venv
   .\.venv\Scripts\activate  # PowerShell
   ```
2. Instalar dependencias base (ajustar segun proyecto):
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn shap lime ipykernel
   ```
3. Registrar el kernel (opcional):
   ```bash
   python -m ipykernel install --user --name portafolio-ml
   ```
4. Abrir Jupyter (`jupyter lab` o `jupyter notebook`), cargar el cuaderno deseado y ejecutar las celdas en orden.

## Sitio estatico
- `docs/index.html` contiene una version en HTML del portafolio lista para GitHub Pages (rama `main` -> `/docs`). El archivo usa estilos responsivos y resume los proyectos con metricas principales.

## Licencia
Todo el contenido se distribuye bajo la licencia Apache 2.0 (ver `LICENSE`).

