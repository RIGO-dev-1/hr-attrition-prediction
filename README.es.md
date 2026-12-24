# hr-attrition-prediction
Predicción de rotación de empleados de principio a fin sobre un dataset desbalanceado: CRISP-DM, pipelines de scikit-learn sin fuga de datos, validación cruzada estratificada y evaluación honesta.

[English version](README.md)

## Datos

Este proyecto usa el dataset "IBM HR Analytics Employee Attrition &
Performance", publicado en Kaggle por pavansubhash:
https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

El dataset es ficticio. Según su descripción, fue creado por científicos de
datos de IBM, así que los resultados no describen a empleados reales.

**Licencia de los datos:** Kaggle indica que la base de datos está bajo la
Open Database License (ODbL) v1.0 y su contenido bajo la Database Contents
License (DbCL) v1.0:
- https://opendatacommons.org/licenses/odbl/1-0/
- https://opendatacommons.org/licenses/dbcl/1-0/

El archivo original se incluye sin modificaciones en `data/raw/` bajo esos
términos. No está cubierto por la licencia MIT de este repositorio. Las
gráficas y tablas de este repositorio son obras producidas a partir de esa
base de datos. El código genera los datos procesados en `data/processed/`,
y estos no se redistribuyen.

## Licencia

El código fuente de este repositorio se publica bajo la licencia MIT (ver
`LICENSE`). El dataset conserva sus propias licencias, descritas arriba.
