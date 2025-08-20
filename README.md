# 📊 Proyecto Telecom X - Parte 2

## 📌 Propósito del Análisis

El objetivo principal de este proyecto es **predecir la cancelación de clientes (Churn)** en una empresa de telecomunicaciones, utilizando variables relevantes relacionadas con contratos, consumo, servicios adicionales y métodos de pago.
El análisis busca no solo obtener un modelo predictivo con buen rendimiento, sino también identificar **factores clave que influyen en la retención de clientes**, para diseñar estrategias efectivas de fidelización.

---

## 📂 Estructura del Proyecto

El proyecto está organizado de la siguiente manera:

telecomx_analysis.ipynb: El cuaderno principal de Google Colab que contiene todo el código para la preparación de datos, análisis exploratorio, modelado predictivo y evaluación.
telecomx_cleaned_data.csv: El archivo CSV que contiene los datos de clientes utilizados para el análisis, después de la limpieza inicial.
/visualizaciones (opcional): Carpeta que podría contener imágenes de gráficos o visualizaciones generadas durante el EDA y el análisis de resultados (si se guardaron como archivos separados).

---

## ⚙️ Preparación de los Datos

### 🔹 Clasificación de Variables

* **Categóricas:** Género, Tipo de contrato, Método de pago, Servicios adicionales (ej. `TechSupport`, `OnlineSecurity`), entre otras.
* **Numéricas:** Tiempo de contrato (`Tenure`), cargos mensuales (`Charges.Monthly`), cargos totales (`Charges.Total`).

### 🔹 Normalización y Codificación

* Se aplicó **One-Hot Encoding** a las variables categóricas.
* Las variables numéricas fueron **normalizadas (escaladas)** para mejorar el desempeño de algoritmos como la **Regresión Logística**.

### 🔹 División en Entrenamiento y Prueba

* Se realizó una división **70% entrenamiento / 30% prueba**, garantizando suficiente información para entrenar y validar los modelos.

### 🔹 Justificación de Modelos

* **Regresión Logística:** permite interpretar coeficientes y entender la relación entre variables y cancelación.
* **Random Forest:** capta relaciones no lineales y ofrece ranking de importancia de variables.

---

## 📊 Análisis Exploratorio de Datos (EDA)

Durante el EDA se obtuvieron varios insights importantes:

1. **Distribución del Churn:** se observó un desbalance moderado (más clientes que permanecen que clientes que cancelan).

   ![Distribución de Churn](visualizations/churn_distribution.png)

2. **Relación de Tenure con Churn:** clientes con menor tiempo en la compañía presentan mayor probabilidad de cancelar.

   ![Relación de Tenure con Churn](visualizations/tenure_churn.png)

3. **Matriz de Correlaciones:** se identificaron variables fuertemente relacionadas, como cargos totales con tiempo de contrato.

   ![Matriz de Correlación](visualizations/correlation_matrix.png)

4. **Importancia de Variables (Random Forest):** tipo de contrato, tenure y servicios adicionales como seguridad y soporte técnico son los factores más influyentes.

   ![Importancia de Variables](visualizations/feature_importance.png)

---

## 🛠️ Ejecución del Proyecto

### 📌 Requisitos Previos

Instalar las siguientes bibliotecas de Python:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 📌 Ejecución

1. Clonar o descargar el repositorio.
2. Abrir el cuaderno `TelecomX_Parte2.ipynb` en **Jupyter Notebook** o **Google Colab**.
4. Ejecutar las celdas en orden para reproducir:

   * Limpieza y preparación de datos.
   * Análisis exploratorio (EDA).
   * Entrenamiento y evaluación de modelos.
   * Interpretación de resultados.

---

## 📈 Conclusiones

* Los **contratos mensuales**, **baja permanencia (tenure)** y la **falta de servicios adicionales** aumentan la probabilidad de cancelación.
* Los **contratos largos** y la **inclusión de soporte técnico y seguridad online** ayudan a retener clientes.
* La combinación de **Regresión Logística y Random Forest** permite tanto una predicción precisa como la interpretación de los factores más relevantes.

---

✍️ Autor: VLADIMIR HENRY GUERRA RAMOS
📅 Proyecto académico/profesional - 2025

