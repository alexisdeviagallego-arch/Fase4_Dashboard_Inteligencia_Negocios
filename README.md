# 📊 Dashboard de Inteligencia de Negocios: Juventud Rural y Productividad

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-F37626.svg?&style=for-the-badge&logo=Jupyter&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Models-FFD21E?style=for-the-badge&color=FFD21E)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)

**Curso:** Métodos Cuantitativos y Cualitativos para los Negocios (107071)  
**Proyecto:** Capital cultural y teoría del comportamiento planificado como determinantes del comportamiento productivo sostenible en la juventud rural del Valle del Cauca.

---

## 🎯 Problemática de Negocio (Paso 4)
Existe la necesidad crítica de comprender cómo el capital cultural y la planificación del comportamiento influyen en la adopción de prácticas productivas sostenibles por parte de los jóvenes rurales en el Valle del Cauca. Resolver esta problemática es fundamental para diseñar estrategias de retención territorial, fomentar el emprendimiento y garantizar el desarrollo agrícola a largo plazo frente a las altas tasas de migración urbana.

## 📁 Arquitectura del Repositorio
* `Fase4_Dashboard_Inteligencia_Negocios.ipynb`: Notebook principal con el código fuente y el pipeline de datos.
* `datos_zotero.csv`: Dataset original extraído de literatura científica (Scopus/Web of Science vía Zotero).
* `Dashboard_Capital_Cultural.pdf`: Dashboard estático consolidado con los reportes gráficos.
* `/images`: Directorio de exportaciones visuales y diagramas de red de Bibliometrix.

---

## 🛠️ Stack Tecnológico y Metodología
Este proyecto integra un pipeline de datos que abarca desde la estadística descriptiva hasta la inteligencia artificial generativa:
* **Mapeo Científico:** Análisis de redes de conocimiento utilizando `Bibliometrix` (R).
* **Procesamiento de Lenguaje Natural (NLP):** Clasificación de sentimientos usando Transformers (`twitter-xlm-roberta-base-sentiment`).
* **Machine Learning Predictivo:** Proyección de series de tiempo mediante `LinearRegression` de Scikit-Learn.
* **Inteligencia Artificial Generativa (LLM):** Interpretación automatizada de resultados mediante el modelo Open Source `Qwen/Qwen1.5-1.8B-Chat` (cuantizado a 4-bits).

---

## 📈 1. Análisis Bibliométrico Avanzado

Se ejecutó un mapeo científico para entender la estructura de la literatura existente sobre juventud rural y emprendimiento, así como su evolución temporal.

### Distribución Histórica
El siguiente gráfico muestra el volumen de artículos publicados por año, evidenciando los picos de interés en la temática:
![Análisis Bibliométrico por Año](images\info-per-year.png)

### Redes de Conocimiento (Bibliometrix)
* **Mapa Temático (Thematic Map):** Identifica los temas motores, nichos y emergentes.
  ![Mapa Temático](images/ThematicMap-2026-04-29.png)
* **Producción Científica por País:**
  ![Producción por País](images/CountryScientificProduction.png)
* **Red de Colaboración y Co-citación:**
  ![Red de Colaboración](images/Collaboration_Network.png)
  ![Red de Co-citación](images/Co_citationNetwork-2026-04-29034443.91407.png)

---

## 🧠 2. NLP y Evolución del Sentimiento

Se evaluó la viabilidad y percepción de las prácticas sostenibles extraídas de los resúmenes científicos. La literatura clasificada presenta un sentimiento uniformemente **Positivo** a lo largo del tiempo, validando el optimismo académico frente a estas intervenciones:
![Evolución del Sentimiento](images/sentimientos.png)

---

## 🤖 3. Predicción de Tendencias (Machine Learning)

El modelo de Regresión Lineal establece una línea de tendencia general que se estabiliza tras el pico de 2023, proyectando un nivel de publicaciones moderado y conservador para los próximos tres años (2027-2029):
![Proyección Machine Learning](images/proyeccion-ml.png)

---

## 📊 4. Reporte Automatizado (LLM Qwen1.5)

**Interpretación de los gráficos:**
Se analizaron 18 artículos, mostrando una presencia persistente de temas relacionados con el desarrollo económico y la innovación en regiones rurales. El sentimiento predominante extraído mediante NLP es positivo, indicando consenso en la capacidad de la economía rural para generar oportunidades. La proyección de Machine Learning sugiere una tendencia de crecimiento moderado y conservador para los próximos tres años en este nicho específico.

**Barreras Identificadas en la Literatura:**
1. Desigualdad social y altas tasas de migración de la juventud hacia zonas urbanas.
2. Brechas en la calidad de la infraestructura local, conectividad y acceso a servicios técnicos.

**Estrategia Recomendada de Negocio:**
Para capitalizar la percepción positiva de la literatura frente a la realidad local del Valle del Cauca, se recomienda desarrollar políticas y programas integrales. Esto incluye:
* Promover la inversión directa para la mejora de infraestructura tecnológica rural.
* Crear programas de educación y capacitación empresarial enfocados en la inclusión productiva de los jóvenes.

---

## 🔑 5. KPIs de Control Estratégico

1. **Tasa de Adopción Sostenible:** Porcentaje de jóvenes que implementan al menos dos prácticas sostenibles (identificadas en la literatura) en sus unidades productivas en los primeros 6 meses.
2. **Índice de Retención Rural:** Tasa de participantes que mantienen su operación agrícola y emprendimientos en el Valle del Cauca frente a los que migran anualmente.

---

## 💻 Instrucciones de Reproducción Local
Para ejecutar el pipeline analítico de este repositorio en un entorno local:
1. Clonar este repositorio.
2. Asegurar un entorno con soporte para GPU (recomendado Google Colab con entorno T4).
3. Instalar las dependencias de Machine Learning y Transformers: `pip install pandas matplotlib seaborn scikit-learn transformers torch bitsandbytes accelerate`
4. Ejecutar las celdas del archivo `Fase4_Dashboard_Inteligencia_Negocios.ipynb` secuencialmente.
