📊 Telecom X – Predicción de Cancelación de Clientes (Churn)
📌 Descripción del proyecto

Este proyecto analiza la cancelación de clientes (Churn) en Telecom X utilizando técnicas de análisis de datos y Machine Learning.

El objetivo principal es identificar los factores que influyen en la cancelación de clientes y desarrollar modelos predictivos capaces de anticipar qué clientes tienen mayor probabilidad de abandonar el servicio.

El proyecto se desarrolló en dos etapas:

Parte 1: Extracción, limpieza y análisis exploratorio de los datos (ETL + EDA).

Parte 2: Construcción y evaluación de modelos predictivos de churn.

Los resultados obtenidos permiten comprender mejor el comportamiento de los clientes y proponer estrategias de retención basadas en datos.

🎯 Objetivos del análisis

Importar y procesar datos desde una API en formato JSON.

Realizar limpieza y transformación de datos (ETL).

Analizar patrones asociados a la cancelación de clientes.

Construir modelos de Machine Learning para predecir churn.

Evaluar el rendimiento de los modelos mediante métricas de clasificación.

Identificar las variables más relevantes en la cancelación.

Proponer estrategias de retención basadas en los resultados.

📂 Fuente de datos

Los datos utilizados provienen del siguiente repositorio:

🔗
https://github.com/ingridcristh/challenge2-data-science-LATAM

Dataset utilizado:

TelecomX_Data.json

El dataset contiene información sobre:

características demográficas de los clientes

servicios contratados

tipo de contrato

método de pago

cargos mensuales y totales

estado de cancelación del cliente (Churn)

⚙️ Tecnologías utilizadas

Python

Google Colab

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Imbalanced-learn

🔄 Metodología del proyecto
1. Extracción y preparación de datos

Los datos fueron importados desde una API en formato JSON y convertidos a un DataFrame de Pandas.

Posteriormente se realizó un proceso de limpieza que incluyó:

revisión de valores nulos

eliminación de columnas irrelevantes

estandarización de variables

conversión de variables categóricas mediante One-Hot Encoding

También se creó una nueva variable llamada Cuentas_Diarias, calculada a partir de los cargos mensuales para obtener una estimación del gasto diario del cliente.

2. Análisis exploratorio de datos (EDA)

Se realizaron diversas visualizaciones para analizar la relación entre las variables y la cancelación de clientes.

Entre los análisis realizados se incluyen:

distribución de clientes que cancelan el servicio

relación entre antigüedad del cliente (tenure) y cancelación

análisis del gasto total en relación con churn

matriz de correlación entre variables

Este análisis permitió identificar patrones importantes en el comportamiento de los clientes.

3. Preparación para Machine Learning

Antes de entrenar los modelos se realizaron las siguientes etapas:

eliminación del identificador del cliente (customerID)

transformación de variables categóricas mediante One-Hot Encoding

análisis del balance de la variable objetivo

estandarización de variables para modelos sensibles a la escala

4. Modelos predictivos

Se entrenaron dos modelos de clasificación para predecir la cancelación de clientes:

Regresión Logística

Este modelo fue utilizado por su interpretabilidad y porque permite analizar la influencia de cada variable en la probabilidad de cancelación.

Dado que es sensible a la escala de los datos, se aplicó normalización utilizando StandardScaler.

Random Forest

Este modelo basado en árboles de decisión fue utilizado por su capacidad para capturar relaciones no lineales entre las variables y manejar interacciones complejas entre los datos.

A diferencia de la regresión logística, no requiere normalización de las variables.

5. Evaluación de modelos

Los modelos fueron evaluados utilizando las siguientes métricas:

Exactitud (Accuracy)

Precisión

Recall

F1-score

Matriz de confusión

Resultados obtenidos:

Modelo	Accuracy	Precision	Recall	F1-score
Regresión Logística	0.795	0.615	0.425	0.503
Random Forest	0.803	0.626	0.470	0.537

El modelo Random Forest obtuvo el mejor desempeño general.

6. Factores más relevantes en la cancelación

El análisis de los modelos permitió identificar variables con mayor influencia en el churn, entre ellas:

Tipo de contrato

Antigüedad del cliente (tenure)

Cargos mensuales

Servicios adicionales como soporte técnico o seguridad

Método de pago

Los clientes con contratos mensuales y menor antigüedad presentan una mayor probabilidad de cancelar el servicio.

7. Estrategias de retención propuestas

A partir de los resultados del análisis se proponen las siguientes estrategias:

incentivar contratos de mayor duración

fortalecer la experiencia de los clientes durante los primeros meses

promover servicios adicionales que aumenten la percepción de valor

utilizar modelos predictivos para identificar clientes con alto riesgo de cancelación

implementar campañas de retención personalizadas

📈 Conclusión

El análisis permitió identificar patrones claros en la cancelación de clientes en Telecom X. Variables como el tipo de contrato, la antigüedad y los cargos mensuales tienen una influencia significativa en el churn.

Entre los modelos evaluados, Random Forest demostró ser el más efectivo para predecir la cancelación de clientes, logrando el mejor equilibrio entre precisión y capacidad de detección.

El uso de modelos predictivos de churn puede ayudar a Telecom X a anticipar la cancelación de clientes y desarrollar estrategias más efectivas para mejorar la retención y la satisfacción de sus usuarios.
