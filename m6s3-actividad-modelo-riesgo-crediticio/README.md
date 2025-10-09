# Analisis PCA para riesgo crediticio

Exploracion de un conjunto sintetico de solicitantes de credito mediante Analisis de Componentes Principales (PCA). El objetivo es condensar ocho variables socioeconomicas en unas pocas dimensiones que resuman la mayor parte de la varianza y permitan visualizar patrones.

## Dataset
- Archivo: `BankData.csv` (incluido en la carpeta).
- Observaciones: 30 solicitudes con las variables `Income`, `Education`, `Age`, `Residence`, `Employ`, `Savings`, `Debt` y `Credit cards`, mas columnas auxiliares `PC1`, `PC2`, `PC3` precalculadas.
- Las variables continuas muestran rangos heterogeneos (ej. ingresos entre 21k y 91k) por lo que se estandarizan antes de aplicar PCA.

## Flujo de trabajo
1. **Carga y limpieza**: se lee el CSV con `pandas` sin pasos adicionales de limpieza (dataset ya consistente).
2. **Escalado**: `StandardScaler` sobre las ocho variables originales para igualar magnitudes (media 0, desviacion 1).
3. **PCA**: reduccion a 3 componentes con `sklearn.decomposition.PCA`.
4. **Visualizaciones**:
   - Scree plot de varianza explicada acumulada.
   - Proyeccion 2D (PC1 vs PC2) para observar posibles agrupaciones o outliers.
   - Loading plot (biplot) con los vectores de contribucion de cada variable sobre PC1 y PC2.

## Resultados clave
- Varianza explicada individual: PC1 = 44.34 %, PC2 = 26.65 %, PC3 = 13.06 %.
- Varianza acumulada: PC1+PC2 = 70.99 %, PC1+PC2+PC3 = 84.05 %.
- Interpretacion de componentes:
  - **PC1** resume factores de estabilidad: edad, residencia y empleo aportan positivamente, mientras que deuda y numero de tarjetas lo hacen en sentido contrario.
  - **PC2** contrapone endeudamiento (`Debt`, `Credit cards`) frente a nivel educativo (`Education`).
- En la proyeccion 2D se identifican grupos aproximados de clientes con perfiles similares y algunos posibles outliers (puntos alejados).

## Requisitos
- Python 3.9+.
- Dependencias principales: `pandas`, `numpy`, `scikit-learn`, `matplotlib`.

Instalacion rapida (PowerShell):
```bash
python -m venv .venv
.\.venv\Scripts\activate
pip install pandas numpy scikit-learn matplotlib
```

## Ejecucion del notebook
1. Activar el entorno virtual (si se creo).
2. Lanzar Jupyter: `jupyter lab` o `jupyter notebook`.
3. Abrir `m6s3-actividad-modelo-riesgo-crediticio.ipynb` y ejecutar las celdas en orden.

## Ideas de extension
- Evaluar mas componentes o graficos 3D para capturar el 85 %+ de varianza con visualizacion.
- Analizar correlaciones originales y aplicar PCA con rotacion para facilitar interpretacion.
- Conectar el PCA con un modelo supervisado (ej. regresion logistica) para ver impacto en una tarea de scoring.

## Licencia
Este proyecto sigue la licencia Apache 2.0 indicada en el archivo `LICENSE` del repositorio.
