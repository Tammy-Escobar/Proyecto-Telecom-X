# **📊 Proyecto Telecom X \- Análisis de Evasión de Clientes (Churn)**

## **🎯 1\. Propósito del Análisis**

De acuerdo con las directrices del **Desafío Telecom X**, la empresa de telecomunicaciones se enfrenta actualmente a un alto índice de evasión de clientes (Churn) sin una causa identificada.

El propósito de este proyecto es aplicar habilidades esenciales de análisis de datos para buscar, tratar y realizar un Análisis Exploratorio de Datos (EDA) sobre la información de los clientes. El objetivo final es limpiar y estructurar estos datos para entregarlos al equipo de Ciencia de Datos, quienes realizarán el análisis predictivo definitivo. A través de este proceso, buscaremos formular las primeras hipótesis y razones fundamentadas sobre los motivos de la evasión.

## **📂 2\. Estructura del Proyecto y Archivos**

El proyecto sigue un flujo de trabajo de extracción, transformación y carga (ETL), organizado en los siguientes archivos principales:

* **TelecomX\_LATAM.ipynb**: Cuaderno principal de Jupyter (ejecutable en Google Colab) que contiene el código fuente en Python. Se divide en tres etapas:  
  * \#📌 Extracción: Conexión a la API y carga del formato JSON.  
  * \#🔧 Transformación: Aplanamiento de datos anidados, limpieza de valores nulos, duplicados y normalización.  
  * \#📊 Carga y análisis: Análisis Exploratorio de Datos (EDA) utilizando Pandas y Matplotlib.  
* **TelecomX\_Data.json**: Archivo de datos crudos obtenido de la API de Telecom X (7,267 registros iniciales).  
* **TelecomX\_diccionario.md**: Diccionario de datos oficial que detalla las 21 variables predictoras y objetivo (ej. Churn, Contract, InternetService, Charges.Monthly).

## **📈 3\. Ejemplos de Gráficos e Insights Obtenidos**

Tras ejecutar la fase de Carga y Análisis, se extrajeron las siguientes conclusiones fundamentales que explican el fenómeno de evasión en la empresa:

* **Insight 1 \- Distribución de Evasión:** Se identificó una tasa de abandono general preocupante (aprox. 26.5%), validando la necesidad de este proyecto.  
* **Insight 2 \- El Tipo de Contrato es Determinante:** La visualización bivariada demostró que la inmensa mayoría de las evasiones ocurren en clientes con contratos **"Month-to-month"** (Mes a mes). Los contratos anuales o bianuales actúan como un fuerte retenedor.  
* **Insight 3 \- Costos Mensuales Elevados:** El histograma de Charges.Monthly reveló que los clientes con facturas mensuales más altas son significativamente más propensos a dejar la empresa, sugiriendo una posible insatisfacción con la relación costo-beneficio de los servicios premium.

## **🚀 4\. Instrucciones para Ejecutar el Notebook**

Para reproducir este análisis de manera local o en la nube, sigue estos pasos:

1. **Clonar el repositorio:**  
   git clone \[URL\_DEL\_REPOSITORIO\]

2. **Entorno de Ejecución:**  
   * Se recomienda abrir el archivo TelecomX\_LATAM.ipynb utilizando **Google Colab**, tal como sugiere el Desafío Telecom X.  
   * Alternativamente, puedes usar Jupyter Notebook o JupyterLab de forma local.  
3. **Dependencias:**  
   Asegúrate de tener instaladas las siguientes librerías de Python:  
   * pandas  
   * matplotlib  
   * json  
4. **Ejecución:**  
   Ejecuta las celdas de forma secuencial, comenzando por el bloque de Extracción, seguido de Transformación, y finalizando con el bloque de Carga y Análisis Exploratorio.