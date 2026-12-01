# 📊 Portafolio de Minería de Datos — 7mo Semestre

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=flat&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![NetworkX](https://img.shields.io/badge/NetworkX-Graph%20Mining-00599C?style=flat)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?style=flat&logo=jupyter&logoColor=white)

> **Autor:** Juan Pablo Cárdenas  
> **Materia:** Minería de Datos (*Data Mining*)  
> **Repositorio:** [`jcpd2806/data-mining`](https://github.com/jcpd2806/data-mining)

---

## 🎯 Presentación del Portafolio

Este repositorio reúne la evolución técnica, laboratorios, prácticas y proyectos desarrollados a lo largo del semestre en la materia de **Minería de Datos**. Abarca el ciclo completo de la ciencia de datos: desde la limpieza, auditoría y geometría de los datos, pasando por arquitecturas de *Data Warehouse*, operaciones OLAP, reglas de asociación, ingeniería de características (*Feature Engineering*) y algoritmos de clusterización, hasta el análisis de redes complejas (grafos simples, bipartitos y multiplex) y la competencia final **Operación Cazadores de Bots**.

---

## 📑 Tabla de Contenidos

- [Estructura del Repositorio](#-estructura-del-repositorio)
- [Competencia Final: Operación Cazadores de Bots](#-competencia-final-operación-cazadores-de-bots)
- [Índice de Unidades y Prácticas del Semestre](#-índice-de-unidades-y-prácticas-del-semestre)
  - [Parcial 1: Limpieza, EDA y Geometría de Datos](#parcial-1-limpieza-eda-y-geometría-de-datos)
  - [Parcial 2: Data Warehouse, OLAP, Reglas de Asociación y Clustering](#parcial-2-data-warehouse-olap-reglas-de-asociación-y-clustering)
  - [Parcial 3: Minería de Grafos y Redes Complejas](#parcial-3-minería-de-grafos-y-redes-complejas)
  - [Reto de Práctica Kaggle: TikTok FYP](#reto-de-práctica-kaggle-tiktok-fyp)
- [Stack Tecnológico](#-stack-tecnológico)
- [Guía de Reproducción Local](#-guía-de-reproducción-local)

---

## 🗂️ Estructura del Repositorio

```text
data-mining/
├── README.md
├── requirements.txt
├── .gitignore
├── 01_Parcial_1_Limpieza_EDA_y_Geometria/              # EDA, limpieza, parsing y transformaciones
├── 02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/ # Esquema estrella, OLAP, Apriori, KMeans/DBSCAN
│   ├── data/                                           # Datasets CSV
│   └── reportes/                                       # Reporte técnico y presentación PDF
├── 03_Parcial_3_Grafos_y_Redes/                        # NetworkX, centralidad, grafos multiplex
│   └── data/                                           # Datasets de vuelos, e-commerce, influencers y trolls
├── 04_Reto_Practica_TikTok_FYP/                        # Práctica tipo competencia Kaggle (OLAP + FE)
└── Operacion_Cazadores_de_Bots/                        # 🏆 Competencia Final del Curso
    ├── Etapa_1_Limpieza_y_Auditoria/                   # Auditoría de perfiles, JSON logs y red de aristas
    └── Etapa_2_Feature_Engineering/                    # Codificación, ratios, clustering y Caja Negra
```

---

## 🏆 Competencia Final: Operación Cazadores de Bots

Proyecto integrador de cierre de semestre enfocado en la detección de granjas de bots y comportamiento coordinado en redes sociales a partir de datos sucios, registros JSON anidados y redes de interacción.

### 📊 Resumen de Resultados por Etapa (Kaggle)

> **Nota:** Actualiza la columna *Macro F1-Score (Kaggle)* con tus puntajes finales del leaderboard público/privado en Kaggle (y agrega la fila de Etapa 3 si subes los artefactos finales).

| Etapa | Carpeta / Notebook | Objetivo Principal | Macro F1-Score (Kaggle) | Estado / Validación |
| :--- | :--- | :--- | :---: | :--- |
| **Etapa 1** | [`Etapa_1_Limpieza_y_Auditoria/01_Limpieza_y_Auditoria.ipynb`](Operacion_Cazadores_de_Bots/Etapa_1_Limpieza_y_Auditoria/01_Limpieza_y_Auditoria.ipynb) | Auditoría de integridad (`0` válido, `1` duplicado, `2` corrupto), limpieza de perfiles/JSON y construcción del grafo de relaciones. | *`Pendiente de ingresar`* | 🟢 **Luz Verde** (`validador_p1.py` 100% aprobado) |
| **Etapa 2** | [`Etapa_2_Feature_Engineering/02_Feature_Engineering.ipynb`](Operacion_Cazadores_de_Bots/Etapa_2_Feature_Engineering/02_Feature_Engineering.ipynb) | Ingeniería de características (*encodings*, transformaciones cíclicas y logarítmicas, ratios y clustering con K-Means) evaluada con `caja_negra_p2.py`. | *`Pendiente de ingresar`* | ✅ Pipeline implementado |
| **Etapa 3** | *`Etapa_3` (Próximamente / por integrar)* | Modelado avanzado y análisis de red para clasificación final de bots. | *`Pendiente de ingresar`* | ⏳ Por integrar |

### 🔎 Hallazgos Clave de la Competencia

* **Etapa 1 — Auditoría y Calidad de Datos:**
  * De **1,250 registros originales** en `raw_perfiles_usuarios.csv`, la auditoría clasificó exactamente **1,000 cuentas válidas (`estado = 0`)**, **120 registros duplicados (`estado = 1`)** y **130 registros corruptos (`estado = 2`)** (fechas futuras `> 2026-11-23`, edades fuera de rango `[13, 100]`, tasas de interacción inválidas, cuentas huérfanas sin respaldo en los logs JSON y centinelas `-999`).
  * Se estandarizaron países (`MEX`, `CHL`, `ESP`, `COL`, `ARG`), formatos de fecha mixtos (`YYYY-MM-DD` y `DD/MM/YYYY`), se eliminó la columna constante `version_api` y se imputaron valores faltantes sin dejar un solo `NaN` en `maestro_usuarios_limpio.csv`.
  * A partir de `raw_actividad_logs.json` se extrajo una red limpia de **14,384 aristas** (`red_interacciones_limpia.csv`) distribuidas en cuatro señales de colusión: **8,256** de `Mismo_Dominio` (`tempmail.xyz`), **3,257** de `Retweet`, **2,032** de `Misma_IP` (destacando IPs compartidas por 19 a 40 cuentas simultáneamente) y **839** de `Misma_Tarjeta`.
* **Etapa 2 — Feature Engineering y Señales Ocultas:**
  * Se aplicó **codificación ordinal** sobre `nivel_verificacion`, **One-Hot Encoding** sobre variables nominales (`pais`, `dispositivo`, `email_domain`), **codificación cíclica seno/coseno** para la estacionalidad de `fecha_creacion` y **transformación `log1p`** sobre variables con cola pesada (`seguidores` y `siguiendo`).
  * Se diseñaron variables de proporción (`likes_per_day`, `ratio_seguidores`) y segmentación no supervisada mediante **K-Means** con selección automática de $k$ por *Silhouette Score* sobre `variance_post_interval_hr` y `edad_usuario` para capturar patrones mecánicos de publicación propios de bots.

---

## 📚 Índice de Unidades y Prácticas del Semestre

### Parcial 1: Limpieza, EDA y Geometría de Datos
Carpeta: [`01_Parcial_1_Limpieza_EDA_y_Geometria/`](01_Parcial_1_Limpieza_EDA_y_Geometria/)

| # | Notebook | Tema / Enfoque Técnico |
| :---: | :--- | :--- |
| 01 | [`01_EDA_Titanic.ipynb`](01_Parcial_1_Limpieza_EDA_y_Geometria/01_EDA_Titanic.ipynb) | Análisis exploratorio inicial y medidas de tendencia central vs. valores atípicos (`Fare`). |
| 02 | [`02_Dirty_Work_Limpieza_Inicial.ipynb`](01_Parcial_1_Limpieza_EDA_y_Geometria/02_Dirty_Work_Limpieza_Inicial.ipynb) | Detección y tratamiento inicial de ruido, nulos y anomalías en datos tabulares. |
| 03 | [`03_Interrogatorio_a_los_Datos.ipynb`](01_Parcial_1_Limpieza_EDA_y_Geometria/03_Interrogatorio_a_los_Datos.ipynb) | Sumarización categórica, tablas de contingencia y consultas analíticas con Pandas. |
| 04 | [`04_Otras_Tecnicas_Sumarizacion.ipynb`](01_Parcial_1_Limpieza_EDA_y_Geometria/04_Otras_Tecnicas_Sumarizacion.ipynb) | Asimetría (*Skewness*), curtosis y análisis de distribuciones. |
| 05 | [`05_El_Parser_Google_PlayStore.ipynb`](01_Parcial_1_Limpieza_EDA_y_Geometria/05_El_Parser_Google_PlayStore.ipynb) | Limpieza y parseo de cadenas sucias sobre Google Play Store (`playstore_clean.csv`). |
| 06 | [`06_El_Parser_Avanzado.ipynb`](01_Parcial_1_Limpieza_EDA_y_Geometria/06_El_Parser_Avanzado.ipynb) | Normalización de unidades de medida heterogéneas y tipos cronológicos. |
| 07 | [`07_Quirofano_de_Datos.ipynb`](01_Parcial_1_Limpieza_EDA_y_Geometria/07_Quirofano_de_Datos.ipynb) | Ingeniería de limpieza profunda e imputación estratégica para modelado predictivo. |
| 08 | [`08_Geometria_de_Datos_I_Clase.ipynb`](01_Parcial_1_Limpieza_EDA_y_Geometria/08_Geometria_de_Datos_I_Clase.ipynb) | Escalamiento de variables y efecto en distancias geométricas (*El Secuestro del Hiperplano*). |
| 09 | [`09_Geometria_de_Datos_I_Tarea.ipynb`](01_Parcial_1_Limpieza_EDA_y_Geometria/09_Geometria_de_Datos_I_Tarea.ipynb) | Comparativa práctica entre `Min-Max Scaling` y `StandardScaler` frente a outliers virales. |
| 10 | [`10_Geometria_de_Datos_II_Clase.ipynb`](01_Parcial_1_Limpieza_EDA_y_Geometria/10_Geometria_de_Datos_II_Clase.ipynb) | Transformaciones no lineales y estabilización de varianza con `log1p`. |
| 11 | [`11_Geometria_de_Datos_II_Tarea.ipynb`](01_Parcial_1_Limpieza_EDA_y_Geometria/11_Geometria_de_Datos_II_Tarea.ipynb) | Diagnóstico de asimetría y corrección de sesgos en datos de mercado. |

---

### Parcial 2: Data Warehouse, OLAP, Reglas de Asociación y Clustering
Carpeta: [`02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/`](02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/)  
Documentos técnicos: [`Reporte_Tecnico_Modelo_Multidimensional.pdf`](02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/reportes/Reporte_Tecnico_Modelo_Multidimensional.pdf) · [`Presentacion_Data_Mining.pdf`](02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/reportes/Presentacion_Data_Mining.pdf)

| # | Notebook | Tema / Enfoque Técnico |
| :---: | :--- | :--- |
| 01 | [`01_Modelo_Multidimensional.ipynb`](02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/01_Modelo_Multidimensional.ipynb) | Construcción y navegación del espacio multidimensional. |
| 02 | [`02_Scouting_Geometrico_Jugadores.ipynb`](02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/02_Scouting_Geometrico_Jugadores.ipynb) | Análisis multidimensional de rendimiento deportivo (mínimo 4 dimensiones). |
| 03 | [`03_Data_Warehouse_Esquema_Estrella.ipynb`](02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/03_Data_Warehouse_Esquema_Estrella.ipynb) | Arquitectura *Star Schema* y pipeline ETL en memoria (caso Banca). |
| 04 | [`04_Data_Warehouse_Liga_Tarea.ipynb`](02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/04_Data_Warehouse_Liga_Tarea.ipynb) | Modelado de esquema estrella y consultas *Roll-up* sobre datos deportivos. |
| 05 | [`05_Operaciones_OLAP_Clase.ipynb`](02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/05_Operaciones_OLAP_Clase.ipynb) | Operaciones *Slice*, *Dice*, *Roll-up*, *Drill-down* y *Pivot* en cubos OLAP. |
| 06 | [`06_Operaciones_OLAP_Spotify.ipynb`](02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/06_Operaciones_OLAP_Spotify.ipynb) | Arquitectura OLAP aplicada al dataset *Most Streamed Spotify Songs 2024*. |
| 07 | [`07_Feature_Engineering_Liga.ipynb`](02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/07_Feature_Engineering_Liga.ipynb) | Preparación de matrices tensoriales: *Label Encoding*, *One-Hot Encoding* y normalización. |
| 08 | [`08_Reglas_Asociacion_Cafe_COVA.ipynb`](02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/08_Reglas_Asociacion_Cafe_COVA.ipynb) | Minería de patrones frecuentes con **Apriori** (`mlxtend`) para diseño de combos. |
| 09 | [`09_Reglas_Asociacion_Spotify.ipynb`](02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/09_Reglas_Asociacion_Spotify.ipynb) | Canastas de canciones y descubrimiento de reglas de asociación en Spotify. |
| 10 | [`10_Reglas_Asociacion_Direccional_GameStore.ipynb`](02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/10_Reglas_Asociacion_Direccional_GameStore.ipynb) | Filtrado direccional (*Confidence*, *Lift*, *Conviction*) para recomendaciones en e-commerce. |
| 11 | [`11_Mineria_con_Restricciones_Amazon_Hub.ipynb`](02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/11_Mineria_con_Restricciones_Amazon_Hub.ipynb) | Minería de patrones sujeta a restricciones logísticas físicas (peso y categorías de riesgo). |
| 12 | [`12_Metodos_de_Clusterizacion.ipynb`](02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/12_Metodos_de_Clusterizacion.ipynb) | *Agglomerative Clustering* aplicado a segmentación de jugadores y detección de anomalías. |
| 13 | [`13_Logistica_Baja_California_KMeans_DBSCAN.ipynb`](02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/13_Logistica_Baja_California_KMeans_DBSCAN.ipynb) | Optimización geoespacial GPS: ubicación de Cedis (**K-Means**) vs. zonas urbanas y ruido (**DBSCAN**). |

---

### Parcial 3: Minería de Grafos y Redes Complejas
Carpeta: [`03_Parcial_3_Grafos_y_Redes/`](03_Parcial_3_Grafos_y_Redes/)

| # | Notebook | Tema / Enfoque Técnico |
| :---: | :--- | :--- |
| 01 | [`01_Introduccion_a_Grafos.ipynb`](03_Parcial_3_Grafos_y_Redes/01_Introduccion_a_Grafos.ipynb) | Formalización matemática de grafos, listas de adyacencia vs. costo en RAM de matrices. |
| 02 | [`02_Analista_de_Vuelos.ipynb`](03_Parcial_3_Grafos_y_Redes/02_Analista_de_Vuelos.ipynb) | Análisis de conectividad aérea (`vuelos_10k.csv`) y comparación de estructuras de representación. |
| 03 | [`03_Extraccion_de_Grafos_Twitch.ipynb`](03_Parcial_3_Grafos_y_Redes/03_Extraccion_de_Grafos_Twitch.ipynb) | Transformación de tablas relacionales a redes dirigidas (caso *raids* y colaboraciones en Twitch). |
| 04 | [`04_Motor_de_Recomendacion_Ecommerce.ipynb`](03_Parcial_3_Grafos_y_Redes/04_Motor_de_Recomendacion_Ecommerce.ipynb) | Grafos bipartitos usuario-producto y proyección de co-compra (`compras_ecommerce.csv`). |
| 05 | [`05_Deteccion_Falso_Influencer.ipynb`](03_Parcial_3_Grafos_y_Redes/05_Deteccion_Falso_Influencer.ipynb) | Métricas de centralidad (*Degree*, *PageRank*, *Betweenness*) para auditar influencers falsos. |
| 06 | [`06_Grafos_Multiplex_Teoria.ipynb`](03_Parcial_3_Grafos_y_Redes/06_Grafos_Multiplex_Teoria.ipynb) | Modelado de redes multicapa con `nx.MultiGraph` frente a grafos simples. |
| 07 | [`07_Desmantelando_Red_Multiplex.ipynb`](03_Parcial_3_Grafos_y_Redes/07_Desmantelando_Red_Multiplex.ipynb) | Detección de anillos coordinados y granjas de trolls combinando múltiples capas de relación. |

---

### Reto de Práctica Kaggle: TikTok FYP
Carpeta: [`04_Reto_Practica_TikTok_FYP/`](04_Reto_Practica_TikTok_FYP/)

* [`Reto_TikTok_FYP.ipynb`](04_Reto_Practica_TikTok_FYP/Reto_TikTok_FYP.ipynb): Simulación integral de competencia Kaggle (*Hackeando el Algoritmo de TikTok*) integrando operaciones OLAP, *Feature Engineering* y generación de predicciones (`train.csv`, `test.csv`).

---

## 🛠️ Stack Tecnológico

* **Lenguaje:** Python 3.10+
* **Manipulación y Análisis de Datos:** `pandas`, `numpy`
* **Machine Learning y Clustering:** `scikit-learn` (`StandardScaler`, `KMeans`, `DBSCAN`, `AgglomerativeClustering`, `LogisticRegression`, `StratifiedKFold`)
* **Minería de Patrones Frecuentes:** `mlxtend` (`apriori`, `association_rules`)
* **Análisis de Grafos y Redes:** `networkx` (`Graph`, `DiGraph`, `MultiGraph`, métricas de centralidad y detección estructural)
* **Visualización:** `matplotlib`, `seaborn`
* **Entorno Interactivo:** Jupyter Notebook / Google Colab

---

## 🚀 Guía de Reproducción Local

Sigue estos pasos para clonar el repositorio y ejecutar cualquiera de los notebooks de forma reproducible:

```bash
# 1. Clonar el repositorio
git clone https://github.com/jcpd2806/data-mining.git
cd data-mining

# 2. Crear y activar un entorno virtual
python3 -m venv .venv
source .venv/bin/activate        # En macOS / Linux
# .venv\Scripts\activate         # En Windows

# 3. Instalar las dependencias del portafolio
pip install -r requirements.txt

# 4. Iniciar Jupyter Notebook
jupyter notebook
```

> **Tip de ejecución:** Abre cada notebook ubicando tu directorio de trabajo en su carpeta correspondiente (por ejemplo, `Operacion_Cazadores_de_Bots/Etapa_1_Limpieza_y_Auditoria/` o `02_Parcial_2_DataWarehouse_Asociacion_y_Clustering/`) para que todas las rutas relativas a los datasets (`data/`, `train_p2.csv`, `validador_p1.py`, `caja_negra_p2.py`) se resuelvan automáticamente.
