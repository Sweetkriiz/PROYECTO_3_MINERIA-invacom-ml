# Proyecto III - Minería de Datos y Machine Learning

**Universidad Técnica Nacional**

**Curso:** ISW-911 Minería de Datos

**Caso de estudio:** Grupo Innova S.A.

**Estudiantes:** Kristel Ramírez, Marco López, Juan Daniel Ulate, Krisley Castro

## Descripción

El proyecto tiene como finalidad aplicar técnicas de minería de datos y algoritmos de Machine Learning para identificar patrones, anticipar escenarios y apoyar la toma de decisiones estratégicas de Grupo Innova S.A.

Se utilizará el conjunto de datos procesado durante el Workshop 4 como fuente principal para el análisis y entrenamiento de los modelos.

## Objetivo general

Desarrollar, entrenar y comparar modelos de Machine Learning que permitan resolver una problemática de negocio mediante técnicas de análisis predictivo.

## Tecnologías

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Git y GitHub

## Estructura del repositorio

| Directorio | Descripción |
|---|---|
| datos/ | Dataset utilizado para el análisis. |
| notebooks/ | Notebooks reproducibles del proyecto. |
| modelos/ | Almacenamiento de modelos entrenados. |
| resultados/ | Gráficos, métricas y resultados. |
| docs/ | Documentación complementaria. |

## Fases del proyecto

### Fase I - Análisis exploratorio y preprocesamiento

Identificación de la variable objetivo, diagnóstico, limpieza, ingeniería de variables y particionado del dataset.

### Fase II - Modelado y entrenamiento

Implementación y ajuste de al menos dos algoritmos de Machine Learning.

### Fase III - Evaluación comparativa

Evaluación de los modelos sobre el conjunto de prueba y selección del modelo más adecuado.

### Fase IV - Impacto y recomendaciones de negocio

Interpretación de los resultados, identificación de las variables más relevantes y formulación de recomendaciones estratégicas.

## Cómo ejecutar el proyecto

1. Instalar las dependencias: `pip install -r requirements.txt`
2. Abrir `notebooks/mineria_datos.ipynb` y ejecutar todas las celdas en orden (*Restart & Run All*).

El notebook corre completo en poco más de un minuto. La semilla global (`SEED = 42`) hace que cada ejecución dé los mismos resultados.

## Resultados

- **Problema:** regresión del precio medio de la electricidad con CVG (₡/kWh), con datos de ARESEP de enero 2025 a agosto 2026.
- **Modelos comparados:** Ridge y Random Forest. **Modelo seleccionado: Random Forest**, con RMSE de 3.29 ₡/kWh, MAE de 1.63 ₡/kWh y R² de 0.985 sobre Test.
- **Modelo guardado:** `modelos/modelo_final_random_forest.joblib` (Pipeline completo); su descripción está en `modelos/modelo_final_info.json`.
- **Tablas y gráficos para la presentación:** carpeta `resultados/`.
- **Reporte renderizado del notebook:** `docs/reporte_mineria_datos.pdf` y `docs/reporte_mineria_datos.html`.

## Estado del proyecto

Completado.
