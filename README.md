# 📊 Proyecto 7: Explorando Drivers de Comportamiento en NovaRetail+

## 🎯 Objetivo del proyecto

NovaRetail+ es una plataforma de comercio electrónico en Latinoamérica con millones de usuarios. Para el cierre del año 2024, el equipo de **Crecimiento y Retención** busca responder la siguiente pregunta de negocio:

> **¿Qué factores del comportamiento del cliente están más fuertemente asociados con el ingreso anual generado?**

Este proyecto tiene como objetivo analizar las relaciones entre variables de comportamiento, demográficas y de negocio de los clientes de NovaRetail+, con el fin de:

- Identificar qué variables de comportamiento (visitas, compras, gasto publicitario, satisfacción, membresía) muestran mayor asociación con el `ingreso_anual`
- Detectar posibles casos de colinealidad o redundancia entre variables, que podrían distorsionar futuras estrategias o modelos
- Evaluar si variables como la satisfacción, la actividad o el tipo de membresía se relacionan con el abandono de clientes
- Generar hallazgos accionables para el equipo de Crecimiento y Retención, e identificar las limitaciones del análisis correlacional como base para futuros modelos predictivos

## 📁 Dataset utilizado

El análisis se realizó sobre un dataset de 15,000 clientes de NovaRetail+ con las siguientes variables:

| Columna | Tipo | Descripción |
|---|---|---|
| `id_cliente` | object | Identificador único del cliente |
| `edad` | float64 | Edad del cliente |
| `nivel_ingreso` | float64 | Nivel de ingreso reportado |
| `visitas_mes` | int64 | Número de visitas mensuales |
| `compras_mes` | int64 | Número de compras mensuales |
| `gasto_publicidad_dirigida` | float64 | Gasto en publicidad dirigida al cliente |
| `satisfaccion` | float64 | Nivel de satisfacción reportado |
| `miembro_premium` | int64 | Indicador binario de membresía premium (0/1) |
| `abandono` | int64 | Indicador binario de abandono (0/1) |
| `tipo_dispositivo` | object | Dispositivo utilizado (categórica) |
| `region` | object | Región geográfica del cliente (categórica) |
| `ingreso_anual` | float64 | **Variable de interés del negocio**: ingreso anual generado por el cliente |

## 🔍 Etapas del análisis

El proyecto se desarrolló en las siguientes fases:

**1. Análisis de correlación general (Heatmap)**
- Cálculo de matriz de correlación de Pearson entre variables numéricas
- Identificación de relaciones fuertes, moderadas y nulas, con foco especial en qué variables se asocian con `ingreso_anual`

**2. Análisis de correlación numérica (Pearson y Spearman)**
- Cálculo detallado para las relaciones más relevantes detectadas en el heatmap:
  - `compras_mes` vs `ingreso_anual`
  - `gasto_publicidad_dirigida` vs `visitas_mes`
  - `visitas_mes` vs `compras_mes`
  - `visitas_mes` vs `ingreso_anual`
- Comparación entre ambos coeficientes para evaluar linealidad vs monotonía

**3. Visualización mediante scatterplots**
- Generación de gráficos de dispersión para cada relación relevante
- Evaluación de dirección, dispersión, outliers y posible colinealidad
- Detección de un patrón no lineal ("U invertida") entre `visitas_mes` e `ingreso_anual`, no capturado adecuadamente por los coeficientes de Pearson/Spearman

**4. Correlación entre variables binarias y continuas (Punto-biserial)**
- Cálculo entre `miembro_premium` / `abandono` y variables continuas (`satisfaccion`, `ingreso_anual`, actividad)

**5. Correlación entre variables categóricas (V de Cramér)**
- Cálculo entre `region`, `tipo_dispositivo`, `miembro_premium` y `abandono`

**6. Síntesis de hallazgos y limitaciones**
- Consolidación de resultados visuales y numéricos en hallazgos accionables para el equipo de Crecimiento y Retención
- Documentación de limitaciones metodológicas y próximos pasos sugeridos

## ▶️ Cómo ejecutar el proyecto

Puedes ejecutar este proyecto de las siguientes formas:

**📌 Opción 1: Google Colab (recomendado)**
1. Abre Google Colab: https://colab.research.google.com/
2. Sube el archivo `.ipynb`
3. Ejecuta las celdas en orden

**📌 Opción 2: Jupyter Notebook local**
1. Instala dependencias:
```bash
pip install pandas numpy matplotlib seaborn scipy
```
2. Abre Jupyter:
```bash
jupyter notebook
```
3. Abre el archivo `.ipynb` y ejecuta las celdas

## 🔁 Guía de reproducción

Para reproducir el análisis correctamente:

1. Cargar el dataset original en un DataFrame (`df`)
2. Ejecutar `df.info()` y `df.describe()` para validar tipos de datos y estadísticos descriptivos
3. Generar la matriz de correlación y el heatmap con `df.corr()` y `sns.heatmap()`
4. Calcular Pearson y Spearman para los pares de variables numéricas relevantes
5. Generar scatterplots individuales por cada par de variables de interés
6. Calcular punto-biserial para pares variable continua–binaria
7. Calcular V de Cramér para pares de variables categóricas/binarias
8. Consolidar e interpretar los hallazgos en función de la pregunta de negocio

## 📌 Resultados clave (drivers de `ingreso_anual`)

- **`compras_mes`** es la variable más fuertemente asociada al `ingreso_anual` (Pearson = 0.967). Sin embargo, esta magnitud tan elevada sugiere una posible redundancia o *data leakage* entre ambas variables; se recomienda verificar su origen antes de usarlas juntas como driver de negocio o en un modelo predictivo
- **`visitas_mes`** muestra una asociación lineal baja con `ingreso_anual` (Pearson = 0.337), pero el scatterplot revela un patrón no lineal en forma de "U invertida": el ingreso anual crece hasta un punto óptimo (~12-16 visitas) y luego decrece, lo que indica que **más visitas no siempre implican mayor ingreso**
- **`gasto_publicidad_dirigida` y `visitas_mes`** muestran una correlación moderada (Pearson = 0.579), indicando que la publicidad dirigida influye en las visitas, pero no es el único factor determinante, y su efecto sobre el `ingreso_anual` sería indirecto
- **`visitas_mes` y `compras_mes`** presentan una correlación débil (Pearson = 0.354), sugiriendo que más visitas no se traducen consistentemente en más compras (y por lo tanto, tampoco en más ingreso)
- **`miembro_premium`** muestra una asociación positiva pero débil con `ingreso_anual` (punto-biserial = 0.093), y es también la variable categórica con mayor asociación frente a `abandono` (V de Cramér = 0.120) del análisis
- **`satisfaccion`, actividad y `abandono`** no muestran relación relevante con `ingreso_anual` (punto-biserial cercano a 0 en todos los casos)
- **`region` y `tipo_dispositivo`** no muestran asociaciones relevantes con `abandono` ni `miembro_premium` (V de Cramér < 0.02 en todos los casos), por lo que no parecen ser drivers relevantes del comportamiento analizado

**Conclusión para el equipo de Crecimiento y Retención:** el driver más fuerte y directo del `ingreso_anual` es `compras_mes` (con la salvedad de la posible redundancia mencionada), mientras que `visitas_mes` y `gasto_publicidad_dirigida` actúan como drivers indirectos y no lineales. Ningún factor aislado explica de forma sólida el `abandono`, lo que sugiere que este fenómeno depende de una combinación de variables no capturada por el análisis de correlación simple.

## ⚠️ Limitaciones

- Correlación no implica causalidad
- Los coeficientes utilizados solo capturan relaciones lineales, monótonas o de asociación simple; no detectan relaciones no lineales, umbrales o interacciones entre variables (como el patrón de "U invertida" en `visitas_mes` vs `ingreso_anual`)
- No se cuenta con el diccionario de datos, por lo que no se puede confirmar si `ingreso_anual` fue derivada de `compras_mes`
- No hay variables temporales disponibles, lo que impide un análisis de tendencias o estacionalidad del ingreso a lo largo del año
- No se han realizado pruebas de significancia estadística (p-values, intervalos de confianza) sobre los coeficientes calculados

## 🛠️ Tecnologías utilizadas

- Python 🐍
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy (`chi2_contingency` para V de Cramér)
- Jupyter Notebook / Google Colab

## 📈 Posibles mejoras futuras

- Validación estadística de los coeficientes mediante pruebas de hipótesis e intervalos de confianza
- Modelado predictivo del `ingreso_anual` (regresión lineal/no lineal, Random Forest, XGBoost) para capturar relaciones no lineales e interacciones entre drivers
- Segmentación adicional por edad, ingreso, región y tipo de dispositivo para identificar subgrupos de alto valor
- Análisis de supervivencia para estudiar el abandono en función de la antigüedad del cliente
- Incorporación de variables temporales y de comportamiento adicionales (quejas, respuesta a promociones)
- Dashboards interactivos (Power BI o Tableau) para que el equipo de Crecimiento y Retención monitoree estos drivers de forma continua
