# 📱 Telecom Customer Plan Prediction

## 🇬🇧 English

### Business Overview

Megaline aims to improve the transition of customers who still use legacy plans toward its newer **Smart** and **Ultra** alternatives.

The objective is to develop a classification model capable of identifying the most suitable plan for each customer based on monthly usage behavior, using information about calls, minutes, messages, and Internet consumption.

This approach transforms customer usage patterns into actionable insights to support data-driven commercial decisions and plan recommendations.

---

### 🎯 Business Objective

Develop and evaluate Machine Learning classification models to identify whether **Smart** or **Ultra** is the most suitable plan based on customer behavior, targeting a minimum accuracy of **0.75** on unseen data.

---

### 📊 Data

The dataset contains **3,214 observations** representing monthly customer behavior.

| Variable | Description |
|---|---|
| `calls` | Number of calls |
| `minutes` | Total call duration in minutes |
| `messages` | Number of text messages |
| `mb_used` | Monthly Internet usage in MB |
| `is_ultra` | Current plan: Ultra (1) / Smart (0) |

The data was split into:

- **60% training**
- **20% validation**
- **20% testing**

---

### 🧠 Modeling Approach

Two classification algorithms were evaluated:

- **Random Forest Classifier**
- **Logistic Regression**

Random Forest was configured with **100 trees (`n_estimators=100`)** and a **maximum depth of 10 (`max_depth=10`)** to control model complexity.

Feature correlation and importance were also evaluated. Due to the strong correlation between `calls` and `minutes`, model performance was tested after removing `calls`. Since this did not improve validation performance, the original variables were retained.

---

### 📈 Model Performance

| Model | Training | Validation | Test |
|---|---:|---:|---:|
| **Random Forest** | **0.895** | **0.815** | **0.812** |
| Logistic Regression | 0.745 | 0.731 | 0.747 |

**Random Forest** achieved the strongest performance, exceeding the required **0.75 accuracy threshold**.

The similar validation and test results indicate consistent performance on unseen data, while the difference compared with training performance suggests an opportunity for further hyperparameter optimization.

---

### 🔎 Key Insights

- **Random Forest** achieved the strongest predictive performance.
- The final model reached **81.2% accuracy on the test set**.
- `mb_used` was the most important feature in the Random Forest model.
- `calls` and `minutes` showed a strong correlation.
- Removing `calls` did not improve validation performance.
- Logistic Regression remained below the required accuracy threshold.

---

### 💼 Business Value

Customer usage behavior provides meaningful signals for differentiating between **Smart** and **Ultra** plans.

The Random Forest model provides an analytical foundation to **support customer plan recommendations based on monthly usage patterns**, enabling a more data-driven commercial approach.

Internet consumption (`mb_used`) emerged as the most influential predictive feature, providing a relevant behavioral signal for customer plan classification.

---

### 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 🇪🇸 Español

### Contexto de negocio

Megaline busca mejorar la transición de clientes que aún utilizan planes heredados hacia sus nuevas alternativas **Smart** y **Ultra**.

El objetivo es desarrollar un modelo de clasificación capaz de identificar el plan más adecuado para cada cliente a partir de su comportamiento mensual, utilizando información sobre llamadas, minutos, mensajes y consumo de Internet.

Este enfoque permite transformar los patrones de consumo de los clientes en información útil para apoyar decisiones comerciales basadas en datos y la recomendación de planes.

---

### 🎯 Objetivo de negocio

Desarrollar y evaluar modelos de Machine Learning capaces de clasificar a los clientes entre los planes **Smart** y **Ultra**, buscando alcanzar una exactitud mínima de **0.75** sobre datos no utilizados durante el entrenamiento.

---

### 📊 Datos

El dataset contiene **3,214 observaciones** correspondientes al comportamiento mensual de los clientes.

| Variable | Descripción |
|---|---|
| `calls` | Número de llamadas realizadas |
| `minutes` | Duración total de llamadas en minutos |
| `messages` | Número de mensajes enviados |
| `mb_used` | Consumo mensual de Internet en MB |
| `is_ultra` | Plan actual: Ultra (1) / Smart (0) |

Los datos fueron divididos en:

- **60% entrenamiento**
- **20% validación**
- **20% prueba**

---

### 🧠 Enfoque de modelado

Se evaluaron dos algoritmos de clasificación:

- **Random Forest Classifier**
- **Logistic Regression**

Random Forest se configuró con **100 árboles (`n_estimators=100`)** y una **profundidad máxima de 10 (`max_depth=10`)** para controlar la complejidad del modelo.

También se analizó la correlación e importancia de las variables. Debido a la alta correlación observada entre `calls` y `minutes`, se evaluó el desempeño eliminando `calls`. Como esta modificación no mejoró el resultado en validación, se mantuvieron las variables originales.

---

### 📈 Desempeño de los modelos

| Modelo | Entrenamiento | Validación | Prueba |
|---|---:|---:|---:|
| **Random Forest** | **0.895** | **0.815** | **0.812** |
| Regresión Logística | 0.745 | 0.731 | 0.747 |

**Random Forest** obtuvo el mejor desempeño y superó el umbral de exactitud establecido de **0.75**.

La similitud entre los resultados de validación y prueba muestra un comportamiento consistente frente a datos no utilizados durante el entrenamiento, mientras que la diferencia respecto al conjunto de entrenamiento señala una oportunidad de ajuste adicional de hiperparámetros.

---

### 🔎 Principales hallazgos

- **Random Forest** presentó el mejor desempeño predictivo.
- El modelo alcanzó una exactitud de **81.2% en el conjunto de prueba**.
- `mb_used` fue la característica con mayor importancia dentro del modelo.
- `calls` y `minutes` presentaron una correlación elevada.
- Eliminar `calls` no mejoró el desempeño en validación.
- La Regresión Logística no alcanzó el umbral mínimo establecido.

---

### 💼 Valor para el negocio

El comportamiento mensual de los clientes contiene señales relevantes para diferenciar entre los planes **Smart** y **Ultra**.

El modelo Random Forest proporciona una base analítica para **apoyar la recomendación de planes según los patrones de consumo de cada cliente**, facilitando un enfoque comercial más orientado a datos.

El consumo de Internet (`mb_used`) destaca como la variable de mayor importancia predictiva, aportando una señal relevante para comprender la clasificación de los clientes.

---

### 🛠️ Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📁 Repository Structure

```text
telecom_customer_plan_prediction/
│
├── README.md
└── customer_plan_prediction_megaline.ipynb
```

---

## 🚀 Skills Demonstrated

`Machine Learning` | `Classification` | `Random Forest` | `Logistic Regression` | `Model Evaluation` | `Feature Analysis` | `Data Analysis` | `Business Analytics`

---

## 👤 Author

**Carolina Caycho**

Business professional integrating **commercial strategy, data analytics and Machine Learning** to support data-driven decision making.