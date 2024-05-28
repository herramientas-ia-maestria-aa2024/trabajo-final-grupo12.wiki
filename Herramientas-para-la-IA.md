# 
![image](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo12/assets/166950634/7c2334a7-0173-42b2-9543-e33d2336ead7)

**Trabajo Final de Herramientas para la IA.**
# Grupo # 12
# Integrantes: 
* Jonathan Mejía
* Tatiana Naranjo
* Mauricio Aigaje

**# Introducción**
El presente trabajo, representa un proyecto de análisis de datos relacionado con la obesidad y utiliza diversas tecnologías y librerías para su desarrollo. La obesidad es un problema de salud pública global que ha aumentado significativamente en las últimas décadas y se asocia con múltiples enfermedades crónicas, como diabetes, enfermedades cardiovasculares y algunos tipos de cáncer.

El objetivo de este proyecto es explorar y analizar un conjunto de datos que se encuentran en un archivo csv  y sql, las cuales contienen información relevante sobre factores relacionados con la obesidad, como género, edad, estatura, peso, historial familiar, consumo de calorías, entre otros. Mediante el uso de técnicas de análisis de datos y visualización mediante gráficas, se pretende obtener insights valiosos sobre relaciones y características asociadas a la obesidad.

El análisis de datos desempeña un papel fundamental en la comprensión de los factores que contribuyen a la obesidad y en la identificación de posibles intervenciones o estrategias para abordar este problema de salud. Al utilizar tecnologías y librerías especializadas en el análisis de datos, se pueden realizar tareas como la limpieza y preparación de datos, el cálculo de métricas relevantes, la generación de visualizaciones interactivas y la obtención de conclusiones basadas en evidencia a partir de los datos.

El proyecto se basa en el uso de tecnologías como Python, Pandas, NumPy, SQLAlchemy y Bokeh, que son ampliamente utilizadas en el análisis de datos y la visualización. Estas herramientas proporcionan funcionalidades avanzadas para el procesamiento y análisis de datos, así como la creación de visualizaciones interactivas y efectivas.

**# Marco teórico de las tecnologías/librerías usadas**

En este proyecto se emplean diversas tecnologías y librerías para el análisis de datos y la visualización. Algunas de ellas son:

1. Pandas: Es una librería de Python utilizada para el análisis y manipulación de datos. Proporciona estructuras de datos flexibles y eficientes para trabajar con datos tabulares.
2. NumPy: Es una librería de Python que se utiliza para realizar cálculos numéricos en el análisis de datos. Proporciona estructuras de datos y funciones para trabajar con matrices y arreglos multidimensionales.
3. SQLAlchemy: Es una librería de Python que proporciona una interfaz para trabajar con bases de datos relacionales. Permite realizar operaciones de consulta y manipulación de datos de manera sencilla.
4. Bokeh: Es una librería de visualización interactiva en Python. Permite crear gráficos interactivos y paneles de control que se pueden visualizar en un navegador web.
5. Matplotlib: Una biblioteca de trazado 2D que produce gráficos de alta calidad en una variedad de formatos y entornos, que van desde scripts simples hasta aplicaciones interactivas.
6. PygWalker: Proporciona una implementación eficiente de este algoritmo en Python, lo que permite segmentar imágenes de forma rápida y precisa.
7. Plotly.graph_objs: Parte de la biblioteca Plotly, ofrece una interfaz orientada a objetos para crear gráficos interactivos y visualizaciones de datos, con soporte para una amplia gama de tipos de gráficos y capacidades de personalización.

**# Descripción del dataset usado**

Se utilizó la plataforma Jupyter Lab para realizar la ejecución del proyecto. El dataset utilizado en este proyecto es un archivo CSV llamado "ObesityDataSet_raw_and_data_sinthetic.csv". Este conjunto de datos proporciona información detallada sobre diferentes variables relacionadas con la obesidad y está diseñado para permitir un análisis exhaustivo de los factores que contribuyen a esta condición.

El dataset contiene una serie de columnas que representan distintas características de los individuos estudiados. Algunas de las columnas más relevantes incluyen:

Nombre: El nombre del individuo registrado en el dataset.
Apellido: El apellido del individuo registrado en el dataset.
Género: El género del individuo, que puede ser masculino o femenino.
Edad: La edad del individuo en años.
Estatura: La estatura del individuo en metros.
Peso: El peso del individuo en kilogramos.
HistorialFamiliar: Una indicación de si el individuo tiene antecedentes familiares de obesidad.
ConsumeCalorias: Una indicación de si el individuo consume calorías de forma regular.
ComidasDiarias: El número de comidas que el individuo realiza diariamente.
AlimentosEntreComidas: Una indicación de si el individuo consume alimentos entre las comidas principales.

Adicional se tiene la base de datos en mysql llamada "obesidad" con las siguientes características:
Nombre, Apellido, Fuma, Agua, ControlCalorias, FrecuenciaEjercicio, TiempoRecreacion, ConsumoAlcohol, MedioTransporte, Obesidad

**# Descripción de los pasos realizados en el proyecto**

El proyecto se divide en varios pasos, que se detallan a continuación:

Lectura y unión de datos: Se lee el archivo CSV y se carga en un DataFrame utilizando la librería Pandas. También se accede a una base de datos MySQL y se lee una tabla adicional desde ella. Se unen ambos conjuntos de datos utilizando las columnas "nombre" y "apellido".

Guardado del DataFrame unido: Se guarda el DataFrame resultado de la unión en un archivo CSV llamado "salida.csv".

Cálculo de nuevas columnas: Se definen varias funciones para calcular nuevas columnas en el DataFrame unido: índice de masa corporal (IMC), categoría de IMC, evaluación de la actividad física, riesgo para la salud y nivel de hidratación.

Visualizaciones con Matplotlib: Se utilizan las funciones de la librería Matplotlib para crear visualizaciones. Una de ellas es un gráfico de barras que muestra la distribución de la obesidad por género.

Verificación y conversión de datos: Se verifican y se convierten las columnas que se van a utilizar a tipo numérico si es necesario. Esto se realiza utilizando la función "pd.to_numeric" de Pandas.

Análisis de peso promedio por grupo de estatura: Se agrupan los datos por grupos de estatura y se calcula el peso promedio en cada grupo. Luego, se crea un gráfico de barras utilizando la librería Matplotlib para visualizar el peso promedio por grupo de estatura.

Preparación de datos para visualizaciones con Bokeh: Se asegura de que las columnas utilizadas sean numéricas y se eliminan las filas con valores NaN en las columnas numéricas.

Visualizaciones con Bokeh: Se utilizan las funciones y clases de la librería Bokeh para crear visualizaciones interactivas. Se generan dos gráficos: un histograma de edades y un gráfico de dispersión de peso vs estatura.

**# Visualizaciones generadas**
1. Gráfico de barras de distribución de obesidad por género: Utilizando la librería Matplotlib, se ha creado un gráfico de barras que muestra la distribución de la obesidad por género. Este gráfico permite visualizar cómo se distribuye la obesidad en hombres y mujeres, proporcionando una visión general de las diferencias entre ambos grupos en términos de prevalencia de obesidad.

![image](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo12/assets/166950634/9d34ae45-f894-4a1c-9748-242974c0626a)

2. Gráfico de barras de peso promedio por grupo de estatura: También utilizando Matplotlib, se ha generado un gráfico de barras que muestra el peso promedio en diferentes grupos de estatura. Este gráfico permite observar cómo varía el peso promedio en función de la estatura, lo que ayuda a identificar posibles tendencias o patrones relacionados con la relación entre estas dos variables.

![image](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo12/assets/166950634/8a56ca88-a59d-40db-9077-7bf7244fcfc8)

3. Histograma de edades: Utilizando la librería Bokeh, se ha creado un histograma interactivo que muestra la distribución de las edades en el conjunto de datos. Este histograma permite identificar la distribución de edades y analizar la concentración de individuos en diferentes rangos de edad.

![image](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo12/assets/166950634/77047570-a25f-4c82-9375-c02b4ec0cc81)

4. Gráfico de dispersión de peso vs estatura: También con Bokeh, se ha generado un gráfico de dispersión interactivo que representa el peso en función de la estatura. Este gráfico permite visualizar la relación entre estas dos variables y detectar posibles patrones o correlaciones entre ellas.

![image](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo12/assets/166950634/ab4c48e1-0bcd-4a38-9ae9-659068b00a68)

5. 
![image](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo12/assets/166950634/d4b89dcb-4cff-4d0e-96e5-3de5e863bb92)

6. 
![image](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo12/assets/166950634/43e0a3b0-fc10-415d-8706-a66a2ff414c6)


**# Conclusiones**

En base al análisis realizado en este proyecto, se pueden obtener diversas conclusiones sobre los datos relacionados con la obesidad:
1. En este proyecto, hemos utilizado diferentes librerías y tecnologías, como Python, Pandas, NumPy, SQLAlchemy, Matplotlib y Bokeh, para realizar un análisis de datos exhaustivo sobre la obesidad. Estas herramientas nos han permitido procesar, limpiar y visualizar los datos de manera efectiva, y generar conocimientos valiosos sobre los factores que contribuyen a esta condición de salud.

2. El uso de librerías especializadas como Python, Pandas, NumPy, SQLAlchemy, Matplotlib y Bokeh en este proyecto ha sido fundamental para el análisis de datos y la generación de visualizaciones relevantes relacionadas con la obesidad. Estas herramientas han proporcionado funcionalidades avanzadas para el procesamiento y análisis de datos, así como la creación de visualizaciones interactivas y efectivas.

3. La combinación de Python y Pandas nos ha permitido realizar operaciones eficientes en grandes conjuntos de datos, como la manipulación, filtrado y agregación de datos. Además, NumPy nos ha brindado funcionalidades para realizar cálculos numéricos y estadísticos de manera eficiente.

4. El uso de estas librerías ha permitido demostrar la importancia del análisis de datos y la visualización en la comprensión de los factores relacionados con la obesidad. Las visualizaciones generadas han facilitado la identificación de tendencias, comparaciones entre variables y la comunicación efectiva de los hallazgos obtenidos a través del análisis de datos.

5. La visualización de los datos a través de gráficos interactivos proporciona una forma efectiva de explorar y comprender mejor los patrones y relaciones presentes en los datos.

**# Bibliografía**

* Pandas: https://pandas.pydata.org/docs/
* NumPy: https://numpy.org/doc/
* SQLAlchemy: https://docs.sqlalchemy.org/
* Bokeh: https://docs.bokeh.org/