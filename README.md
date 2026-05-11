# Vino_Portugues

Aplicación Streamlit para segmentar vinos tintos (Vinho Verde) con clustering jerárquico y K-Means.

## Requisitos
- Python 3.10+
- Dependencias del `requirements.txt` o instalar manualmente:
  ```bash
  pip install streamlit pandas numpy seaborn matplotlib plotly scikit-learn scipy
  ```

## Ejecución
```bash
streamlit run Presentacion_M3.py
```

En la barra lateral encontrarás:
- Navegación por secciones.
- Botones para **descargar el PDF** del proyecto (`Proyecto Final.pdf`) y el **notebook** (`Proyecto_Final.ipynb`).

## Rendimiento
Se añadieron funciones con `st.cache_data` para:
- Cargar el dataset `winequality-red.csv`.
- Estandarizar datos y reducir dimensión con PCA.
- Calcular clustering jerárquico, t-SNE y métricas de K-Means.
- Leer los archivos descargables.

Esto evita recomputar pasos pesados entre interacciones manteniendo los mismos parámetros y resultados.