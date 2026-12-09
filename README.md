# toolbox_ml

[![Python](https://img.shields.io/badge/python-3.10%2B-blue)]()
[![Tests](https://img.shields.io/badge/tests-pytest-0A9EDC?logo=pytest&logoColor=white)]()
[![pandas](https://img.shields.io/badge/pandas-EDA-150458)]()
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)]()

## Problema y Solución

El análisis exploratorio y la selección de variables para modelos de regresión obligan a repetir las mismas tareas manuales en cada proyecto: revisar nulos y cardinalidad, tipificar columnas y comprobar qué variables se relacionan con el target.

Este paquete de Python resuelve ese problema con funciones reutilizables de EDA y selección de features, que combinan resúmenes estadísticos, correlaciones y tests de hipótesis (Mann-Whitney U, ANOVA) con visualizaciones listas para usar.

## Tech Stack

- Lenguaje: Python 3.10+
- Datos y estadística: pandas, numpy, scipy
- Visualización: matplotlib, seaborn
- Machine Learning: scikit-learn
- Tests: pytest

## Instalación

```bash
git clone https://github.com/maximzip/TC-Toolbox-ML.git
cd TC-Toolbox-ML
python -m venv venv
source venv/bin/activate   # Mac/Linux
# venv\Scripts\activate    # Windows
pip install -r requirements.txt
pip install -e .
```

## Uso / Demo

```python
from toolbox_ml.eda.core import describe_df, tipifica_variables

describe_df(df)
tipifica_variables(df, umbral_categoria=10, umbral_continua=30.0)
```

| Función | Qué hace |
|---|---|
| `describe_df(df)` | Resumen por columna: tipo, % nulos, valores únicos y % cardinalidad |
| `tipifica_variables(df, umbral_categoria, umbral_continua)` | Sugiere el tipo: binaria, categórica, numérica discreta o continua |
| `get_features_num_regression(df, target_col, umbral_corr, pvalue=None)` | Columnas numéricas correlacionadas con el target por encima del umbral |
| `plot_features_num_regression(df, target_col, columns, umbral_corr, pvalue=None)` | Pairplots de las columnas numéricas frente al target |
| `get_features_cat_regression(df, target_col, pvalue=0.05)` | Columnas categóricas con relación significativa con el target |
| `plot_features_cat_regression(df, target_col, columns, pvalue=0.05, with_individual_plot=False)` | Histogramas agrupados de las columnas categóricas |

Demo completa con un dataset real en `notebooks/demo.ipynb`.

## Estructura del proyecto

```
notebooks/     -> notebook de demostración (demo.ipynb)
tests/         -> tests con pytest (pytest tests/ -v)
toolbox_ml/    -> código fuente del paquete (toolbox_ml/eda/core.py)
```

## Equipo

| Nombre | Rol | Aportación |
|---|---|---|
| Victoria | Scrum Master | Integración final y notebook demo |
| Maksym | Dev 1 | Setup del repo, `describe_df`, `tipifica_variables` |
| Pablo | Dev 2 | `get/plot_features_num_regression` |
| Daniel | Dev 3 | `get/plot_features_cat_regression` |
| Ana | Dev 4 | Bonus |

Maksym · [LinkedIn](https://linkedin.com/in/maksym-chaika-data) · [maksymchaikamc@gmail.com]

Proyecto educativo . 2026
