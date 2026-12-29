# Predicción del abandono de clientes (*churn*) en telecomunicaciones

**Seminario Investigativo — Ciencia de Datos, Universidad del Norte**
**Autor:** Mateo Andrés Molinares Téllez

Proyecto de investigación sobre la predicción y el análisis de los factores asociados al abandono de clientes en una empresa de telecomunicaciones mediante Machine Learning. Este repositorio contiene el **Análisis Exploratorio de Datos (EDA)** del proyecto.


> Esta fue la primera entrega. El proyecto terminado, con nueve modelos y uno propio, está en [prediccion-churn-telecom](https://github.com/MatthewSSGSS/prediccion-churn-telecom).

---

## Contenido

| Archivo | Descripción |
|---|---|
| [`EDA_Churn_Cell2Cell.ipynb`](EDA_Churn_Cell2Cell.ipynb) | Notebook con el EDA completo: 17 secciones con código, gráficos, pruebas estadísticas e interpretación |
| `data/cell2celltrain.csv` | Dataset Cell2Cell (51,047 clientes, 58 variables) |
| `docs/Cell2Cell-Data-Documentation.pdf` | Documentación oficial de las variables (Duke University) |
| `docs/Primera_entrega_Seminario.pdf` | Primera entrega del proyecto (planteamiento, antecedentes, objetivos) |

 El notebook se puede leer directamente en GitHub con todos sus gráficos, sin necesidad de ejecutarlo.

---

## Los datos

**Cell2Cell** es un dataset con **datos reales** de clientes de una operadora de telefonía móvil de Estados Unidos (anónima por confidencialidad), publicado por el *Teradata Center for Customer Relationship Management* de la **Fuqua School of Business, Duke University**. Se utilizó en un torneo académico de modelos de churn cuyos resultados se publicaron en Neslin et al. (2006).

- **51,047 clientes** y **58 variables**: facturación, uso del servicio, calidad de las llamadas, relación con la empresa, características del equipo celular y datos demográficos.
- **Variable objetivo (`Churn`)**: el cliente abandonó la empresa entre 31 y 60 días después de la fecha de observación.
- Las variables de uso son promedios de los 4 meses previos a la observación.

---

## Contenido del EDA

0. Contexto del dataset
1. Configuración del entorno
2. Carga de datos y estructura general
3. Diccionario de variables
4. Tipos de datos
5. Valores faltantes (explícitos y ocultos)
6. Duplicados e inconsistencias
7. Estadísticas descriptivas
8. Variable objetivo: `Churn`
9. Análisis univariado — variables numéricas
10. Análisis univariado — variables categóricas
11. Valores atípicos (*outliers*)
12. Análisis bivariado — variables numéricas vs. `Churn` (U de Mann-Whitney + correlación de Spearman)
13. La antigüedad del cliente y el "efecto del mes 11"
14. Análisis bivariado — variables categóricas vs. `Churn` (Chi-cuadrado + V de Cramér)
15. Correlación y multicolinealidad
16. Análisis multivariado: segmentos de riesgo
17. Conclusiones, limitaciones y decisiones para el modelado

---

## Hallazgos principales

1. **Desbalance de clases:** 28.8% de los clientes abandona, lo que exige métricas como recall, F1 y AUC-ROC, además de técnicas de balanceo.
2. **Efecto del fin de contrato:** el churn se dispara en los meses 11 y 12 de antigüedad (**44.6%** y **40.2%**), probablemente por el vencimiento de contratos de un año.
3. **Edad del equipo:** con más de unos 9 meses con el mismo celular, el churn sube de ≈20% a ≈34%.
4. **Llamadas a retención:** quienes llamaron al equipo de retención abandonan en un **45%** (58.2% si además están cerca del fin del contrato).
5. **Hallazgos contraintuitivos:** los clientes con mejor calificación crediticia abandonan más, y quienes más llaman a servicio al cliente abandonan menos.
6. **El churn es multicausal:** ninguna variable por sí sola tiene una relación fuerte con el abandono (|ρ| ≤ 0.12), lo que justifica el uso de modelos de Machine Learning.

---

## Cómo ejecutarlo

```bash
git clone <url-de-este-repositorio>
cd <nombre-del-repositorio>
pip install -r requirements.txt
jupyter notebook EDA_Churn_Cell2Cell.ipynb
```

También se puede abrir en **VS Code** (extensiones *Python* y *Jupyter*) o en **Google Colab**.

---

## 📚 Referencias

- Neslin, S. A., Gupta, S., Kamakura, W., Lu, J., & Mason, C. H. (2006). Defection Detection: Measuring and Understanding the Predictive Accuracy of Customer Churn Models. *Journal of Marketing Research, 43*(2), 204–211. https://doi.org/10.1509/jmkr.43.2.204
- Teradata Center for Customer Relationship Management, Duke University. *Cell2Cell: The Churn Game — Database Documentation.*
- Dataset en Kaggle: [telecom churn (cell2cell)](https://www.kaggle.com/datasets/jpacse/datasets-for-churn-telecom)
