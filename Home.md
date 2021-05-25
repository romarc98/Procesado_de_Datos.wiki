Bienvenidos al proyecto! 

Soy MARC ROMÁN PORRAS, único componente del grupo* (ver final del documento) y alumno del grado en Ciencia de Datos.

A continuación se describe brevemente la composición del proyecto en cuanto a ficheros y archivos presentados:

En términos generales, el trabajo se fundamenta entorno a la información que el DataSet winequality-red.csv nos proporciona. Dicho Dataset, se compone de información relativa a vinos tal como diferentes tipos de acidez, alcohol, azúcar, calidad... La motivación del presente análisis de datos que se presenta en este proyecto, tal y como se indica en la resolución de este, se fundamenta en algo tan subjetivo y objetivo a la vez para el sector vitivinícola, y para la sociedad en general, como es la calidad de un vino. Analizaremos los datos y presentaremos diferentes análisis para corroborar qué factores afectan y/o componen un vino en términos de calidad, conociendo de primera mano de que en el sector, se advierte que un vino sin acidez, es un vino muerto...

Con esto en el aire, nos disponemos a presentar la estructura del proyecto para que esta pueda leerse e interpretarse debidamente.

En <>code encontramos la siguiente estructura lineal de ficheros (ya que no se dispone ninguna carpeta siendo únicamente ficheros):

>> .gitignore
>> .Rdata
>> .Rhistory
>>  Preprocesado_de_Datos.rmd
>>  Preprocesado_de_Datos.html
>>  Preprocesado_de_Datos.pdf
>>  winequality-red.csv
>>  WINE_CLEAN.csv

Una vez familiarizados con la estructura, a continuación describimos como leer al análisis:

La resolución de todo el ejercicio y por ende del análisis, se puede leer desde el fichero output principal **Preprocesado_de_Datos.pdf**. También, se ha dispuesto un fichero con el mismo nombre en formato .html que contiene la misma información que el anterior, para el lector que lo prefiera...

El análisis ha sido creado en un fichero .rmd, el cual identificamos como Preprocesado_de_Datos.rmd y contiene el código insertado en fragmentos y codificado en R, con el cual se han obtenido la totalidad de resultados del ejercicio. 

En relación a los ficheros .csv, winequality-red.csv se corresponde con el fichero que se ha usado como Dataset principal para la ejecución del análisis de datos de vinos. Este Dataset, se ha Preprocesado, como indica el nombre de los ficheros y se ha usado posteriormente para llevar a cabo un análisis estadístico completo que encontramos en **Preprocesado_de_Datos.pdf**.

Por último, WINE_CLEAN.csv se corresponde con el fichero final "limpio", el cual se ha guardado con la sentencia usada al final del análisis y representado como fichero tratado con respecto al Dataset original en base a outliers, missings, etc... En este último punto, debo comentar a pesar de que se le ha proporcionado una sentencia para llevar a cabo el redondeo de los decimales de todas las columnas del Dataset original, tal y como se podrá ver en los ficheros, aún y así el fichero limpio presenta en su formato algún valor que se aleja en número de decimales... A pesar de eso y como se verá en el análisis, los datos del fichero original han sido tratados para proceder con el análisis de datos que nos ha permitido dar respuesta a las cuestiones planteadas en relación al vino y a su calidad.

Para acabar, los ficheros .gitignore, .Rdata y .Rhistory, no tiene un uso específico y no deben consultarse para el entendimiento del proytecto. Estos se corresponden con ficheros binarios tanto del proyecto de GIT en si implantado en Rstudio, como binarios del propio RStudio tras la ejecución de nuestro fichero .rmd. Estos nos pueden ser útiles aunque no imprescindibles si nos descargamos en Local el proyecto y ejecutamos el .rmd desde Rstudio.

Sin más preámbulos, SALUT!


* ** En este punto anexo a la WIKI, comentar que a pesar de que la actividad está pensada para llevarse a cabo en parejas, por mi situación laboral actual y la dificultad de agendar y cuadrar un equipo a causa de la irregularidad de esta, me he visto incapaz de trabajar esta asignatura y proyecto en grupo y/o pareja y ese es el motivo por el cual lo he presentado por mi cuenta por lo que ante todo me disculpo. No me puedo implicar en un equipo por parejas ya que no sé qué disponibilidad voy a tener yo mismo hasta finalizar el día y/o la semana y no quiero arrastrar a nadie por este hecho...** *







