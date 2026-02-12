# Detección de Fraude en Tarjetas de Crédito

## Descripción

Proyecto end-to-end de Machine Learning para la detección de fraude en transacciones con tarjeta de crédito. Se desarrolla un modelo predictivo completo, desde el análisis exploratorio hasta la interpretación de decisiones individuales.

El dataset es sintético pero reproduce un escenario realista con fuerte desbalanceo de clases (~1.6% fraude).

## Fuente de los Datos

El dataset utilizado en este proyecto ha sido obtenido de Kaggle:

Credit Card Fraud Detection Dataset  
Autor: miadul  

https://www.kaggle.com/datasets/miadul/credit-card-fraud-detection-dataset

Se trata de un dataset sintético diseñado con fines educativos e investigativos, que reproduce patrones realistas de fraude financiero.

## Objetivo

Desarrollar un modelo capaz de:

- Maximizar la detección de fraudes (recall)
- Controlar falsos positivos
- Garantizar interpretabilidad y transparencia


## Metodología

El proyecto se estructura en cuatro fases:

### Análisis Exploratorio (EDA)
- Estudio del desbalanceo
- Comparación fraude vs no fraude
- Identificación de patrones transaccionales

### Preprocesamiento
- División train/test estratificada
- Escalado de variables numéricas
- One-Hot Encoding para variables categóricas
- Construcción de pipeline con `ColumnTransformer`

### Modelado
Modelos evaluados:
- Regresión Logística (baseline)
- Random Forest
- XGBoost

Métricas:
- Recall (principal)
- Precisión
- F1-score
- ROC-AUC

Se selecciona un **Random Forest optimizado** por su equilibrio entre rendimiento e interpretabilidad.

### Interpretabilidad
- Importancia global de variables
- Interpretación local mediante SHAP
- Comparación de casos fraudulentos y no fraudulentos

## Estructura
```bash
deteccion_fraude/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_modeling.ipynb
│   └── 04_interpretability.ipynb
│
├── artifacts/
│   ├── preprocessing_pipeline.joblib
│   └── fraud_detection_model.joblib
│
├── requirements.txt
└── README.md
```

## Tecnologías

- Python 3.10+
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- SHAP
- Matplotlib / Seaborn

## Instalación

```bash
pip install -r requirements.txt
```
