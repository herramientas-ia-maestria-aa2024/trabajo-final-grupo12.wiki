## **Descripción del dataset usado**

Se utilizó la plataforma Jupyter Lab para realizar la ejecución del proyecto. El dataset utilizado en este proyecto es un archivo CSV llamado "ObesityDataSet_raw_and_data_sinthetic.csv". Este conjunto de datos proporciona información detallada sobre diferentes variables relacionadas con la obesidad y está diseñado para permitir un análisis exhaustivo de los factores que contribuyen a esta condición.

El dataset contiene una serie de columnas que representan distintas características de los individuos estudiados. Algunas de las columnas más relevantes incluyen:

* Nombre: El nombre del individuo registrado en el dataset.
* Apellido: El apellido del individuo registrado en el dataset.
* Género: El género del individuo, que puede ser masculino o femenino.
* Edad: La edad del individuo en años.
* Estatura: La estatura del individuo en metros.
* Peso: El peso del individuo en kilogramos.
* HistorialFamiliar: Una indicación de si el individuo tiene antecedentes familiares de obesidad.
* ConsumeCalorias: Una indicación de si el individuo consume calorías de forma regular.
* ComidasDiarias: El número de comidas que el individuo realiza diariamente.
* AlimentosEntreComidas: Una indicación de si el individuo consume alimentos entre las comidas principales.

Adicional se tiene la base de datos en mysql llamada "obesidad" con las siguientes características:
Nombre, Apellido, Fuma, Agua, ControlCalorias, FrecuenciaEjercicio, TiempoRecreacion, ConsumoAlcohol, MedioTransporte, Obesidad

## **Descripción de los pasos realizados en el proyecto**

El proyecto se divide en varios pasos, que se detallan a continuación:

Lectura y unión de datos: Se lee el archivo CSV y se carga en un DataFrame utilizando la librería Pandas. También se accede a una base de datos MySQL y se lee una tabla adicional desde ella. Se unen ambos conjuntos de datos utilizando las columnas "nombre" y "apellido".

Guardado del DataFrame unido: Se guarda el DataFrame resultado de la unión en un archivo CSV llamado "salida.csv".

Cálculo de nuevas columnas: Se definen varias funciones para calcular nuevas columnas en el DataFrame unido: índice de masa corporal (IMC), categoría de IMC, evaluación de la actividad física, riesgo para la salud y nivel de hidratación.

Visualizaciones con Matplotlib: Se utilizan las funciones de la librería Matplotlib para crear visualizaciones. Una de ellas es un gráfico de barras que muestra la distribución de la obesidad por género.

Verificación y conversión de datos: Se verifican y se convierten las columnas que se van a utilizar a tipo numérico si es necesario. Esto se realiza utilizando la función "pd.to_numeric" de Pandas.

Análisis de peso promedio por grupo de estatura: Se agrupan los datos por grupos de estatura y se calcula el peso promedio en cada grupo. Luego, se crea un gráfico de barras utilizando la librería Matplotlib para visualizar el peso promedio por grupo de estatura.

Preparación de datos para visualizaciones con Bokeh: Se asegura de que las columnas utilizadas sean numéricas y se eliminan las filas con valores NaN en las columnas numéricas.

Visualizaciones con Bokeh: Se utilizan las funciones y clases de la librería Bokeh para crear visualizaciones interactivas. Se generan dos gráficos: un histograma de edades y un gráfico de dispersión de peso vs estatura.