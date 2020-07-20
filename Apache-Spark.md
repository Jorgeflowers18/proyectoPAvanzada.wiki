## ¿Qué es Apache Spark?

Apache spark es un framework desarrollado con fuente en el proyecto Apache, lo que significa que es Open Source, este framework es una evolución del Hadoop, ya que en Hadoop no se aprovechaba al máximo el procesamiento dividido. Como Macías, M., et. all (2016). declara, "spark es una plataforma diseñada para mejorar la velocidad y el rendimiento de las aplicaciones big data." Consta de diferentes APIs y módulos los cuales ayudan a través de el ciclo de vida del dato, como es el soporte para análisis interactivo de datos con su estrecha relación con SQL.

<p align = "center"> <img src="https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/images/spark_logo.png" width = "700"> </p>

### ¿Quién creó Apache Spark?
La idea del proyecto Apache Spark fue desarrollada por Matei Zaharia, informático especializado en grandes volúmenes de datos, sistemas distribuidos, y la computación en la nube. Es co-fundador y jefe de tecnología de Databricks, y un profesor asistente de ciencias de la computación en la Universidad de Stanford.
Matei Zaharia desarrolló el código base en la  Universidad de California, Berkeley's AMPLab, después de esto decidió donar el código base de Spark a la Apache Software Foundation. 

* * *

## ¿Cómo Funciona Apache Spark?
Al ser una evolución de Hadoop, Apache Spark es un motor de procesamiento distribuido, es decir organiza el procesamiento de un gran volumen de datos en una red de computadoras llamada _cluster_, aunque tenga un funcionamiento parecido al de Hadoop, Spark no almacena datos, este es la clave de su velocidad y eficiencia, pues su procesamiento ocurre en memoria.

* * *

## Características de Apache Spark

* Está integrado con Apache Hadoop.
* Trabaja en memoria, con lo que se consigue mucha mayor velocidad de procesamiento.
* También permite trabajar en disco. De esta manera si por ejemplo tenemos un fichero muy grande o una cantidad de información que no cabe en memoria, la herramienta permite almacenar parte en disco, lo que hace perder velocidad. Esto hace que tengamos que intentar encontrar el equilibrio entre lo que se almacena en memoria y lo que se almacena en disco, para tener una buena velocidad y para que el coste no sea demasiado elevado, ya que la memoria siempre es bastante más cara que el disco.
* Nos proporciona API para Java, Scala, Python y R.
* Permite el procesamiento en tiempo real, con un módulo llamado Spark Streaming, que combinado con Spark SQL nos va a permitir el procesamiento en tiempo real de los datos. Conforme vayamos inyectando los datos podemos ir transformándolos y volcándolos a un resultado final.
* Resilient Distributed Dataset (RDD): Usa la evaluación perezosa, lo que significa es que todas las transformaciones que vamos realizando sobre los RDD, no se resuelven, si no que se van almacenando en un grafo acíclico dirigido (DAG), y cuando ejecutamos una acción, es decir, cuando la herramienta no tenga más opción que ejecutar todas las transformaciones, será cuando se ejecuten. Esto es un arma de doble filo, ya que tiene una ventaja y un inconveniente. La ventaja es que se gana velocidad al no ir realizando las transformaciones continuamente, sino solo cuando es necesario. El inconveniente es que si alguna transformación eleva algún tipo de excepción, la misma no se va a detectar hasta que no se ejecute la acción, por lo que es más difícil de debuggear o programar.

* * *

## ¿En donde se utiliza Apache Spark?

Apache Spark está desplazando por completo a Hadoop, aun más debido a que Spark se basa en Hadoop, Apache Spark es la solución líder en el campo del análisis y procesamiento de datos en Big Data y Machine Learning, posee más de mil contribuyentes de más de 250 organizaciones diferentes.

### Las principales ventaja de Apache Spark en Big Data son:

-Velocidad: su diseño se ha enfocado en optimizar el rendimiento en el procesamiento de datos a gran escala, aprovechando conceptos como el procesamiento en memoria y otras optimizaciones. Es una 100 veces más rápido que Hadoop y además consiguió el récord mundial de clasificación de datos a gran escala almacenados en disco.

-Facilidad de uso: dispone de APIs sencillas de utilizar para trabajar con grandes conjuntos de datos. Tiene más de 100 operadores para transformarlos y manipular datos semiestructurados.

-Motor unificado: viene empaquetado con bibliotecas de nivel superior, que incluyen soporte para consultas SQL, transmisión de datos, aprendizaje automático y procesamiento de gráficos. Estas bibliotecas estándar aumentan la productividad del desarrollador y se pueden combinar sin problemas para crear flujos de trabajo complejos.

***

## Instalación de Apache Spark

Primeramente vamos a indicar los requisitos para su instalación de forma local en nuestro computador:

### Requisitos

1. Para la ejecución de Apache Spark es necesario que tenga instalada la Máquina Virtual de Java (JVM, por sus siglas en inglés), según la documentación de Spark funciona con **Java 8 o superior**, para verificar si se tiene instalado y su versión únicamente se debe dirigir a consola y digitar `java -version`.

<p align = "center"> <img src="https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/images/verificacionJava.PNG?raw=true" width = "700"> </p>

En este caso empleamos la [versión 8 de Java](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html) y por la arquitectura de nuestro ordenador empleamos la versión de **64 bits**.

Recuerde verificar luego de la instalación que se encuentre disponible en el PATH, adicionalmente también es necesaria la variable de entorno JAVA_HOME apuntando correctamente a la carpeta de instalación de Java.

2. [Scala](https://www.scala-lang.org/download/) en donde igualmente como requisito necesita tener previamente Java 8 JDK instalado y se puede realizar su instalación según la documentación del vínculo enlazado, en este caso únicamente se realizó la descarga de [sbt](https://www.scala-sbt.org/download.html?_ga=2.79633245.895699545.1595206255-894039967.1595206169) que es una herramienta de compilación de código abierto para proyectos tanto de Scala y Java, similar a Maven.

Una vez descargados o instalados los requisitos podemos proceder a la instalación de Apache Spark.

### Instalación y ejecución

#### Instalación

La documentación respectiva respecto a Spark la podemos encontrar desde su [página web](https://spark.apache.org/), en este caso para su instalación debemos dirigirnos a la pestaña _Download_, vamos a fijarnos específicamente en:

![](https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/images/installSpark.PNG?raw=true)

Se deberá seleccionar la versión de su lanzamiento, recomendamos no usar algún versión que contenga la palabra **preview** ya que son versiones de prueba y puede no ser muy estable. Adicionalmente se debe elergir el paquete y podemos proceder al link generado según las especificaciones brindadas donde nos redirigirá al sitio web con el archivo a descargar.

#### Ejecución

Primeramente debemos seleccionar el directorio, ahí es donde procedemos a descomprimir el archivo WinRAR descargado y va a contener elementos como los siguientes según lo descargado que en este caso fue la versión de Spark 2.4.6 con el paquete Hadoop 2.7:

<p align = "center"> <img src="https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/images/captura_carpetaSpark.PNG" width = "600"> </p>

Todo lo que necesitamos para ejecutar nuestra instalación de Apache Spark se encuentra dentro de su carpeta de instalación, específicamente en la carpeta 
denominada _bin_ que es donde se encuentra el archivo para ejecutar nuestro entorno.

<p align = "center"> <img src="https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/images/captura_binSpark.PNG" width = "600"> </p>

Procedemos a copiar la ruta del directorio de spark, de la carpeta bin específicamente y nos dirigimos a la misma desde consola con el comando cd, por ejemplo: `cd C:\Users\luisf\spark-2.4.6-bin-hadoop2.7\bin` una vez que nos encontremos en la carpeta digitamos `spark-shell.cmd` y verificamos que se abre correctamente mostrando lo siguiente:

<p align = "center"> <img src="https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/images/ejecucionSpark.PNG" width = "600"> </p>

# Bibliografía

Macías, M., Gómez, M., Tous, R., & Torres, J. (2016). Introducción a Apache Spark. Editorial UOC.

Apache Spark: una herramienta clave para Big Data. (2020, 7 mayo). unirRevista. https://www.unir.net/ingenieria/revista/noticias/apache-spark-big-data/549204985652/

Apache Spark. (n.d.). Apache Spark. Lightning-fast unified analytics engine. https://spark.apache.org/

