## Spark SQL
Debido al éxito de Apache Spark desde el año 2013 cuando pasó a ser parte del proyecto Apache se ingenieran varias ideas para poder seguir incrementando la eficacia de Spark en el manejo de Big Data a través de clusters. 
Por eso para facilitar el manejo de archivos de Big Data se desarrolló un Lenguaje Específico de Dominio o DSL por sus siglas en inglés.

#### Funcioanmiento de Spark SQL

Los DataFrames son conjuntos de datos distribuidos y organizados por columnas que pueden ser construidos a partir de diversas fuentes de datos como Cassandra, HIVE, Elastic Search, JDBC, ficheros csv, json, avro, etc. o directamente desde un RDD ya existente. Por explicarlo de una forma más sencilla, los DataFrames son conceptualmente equivalentes a las tablas de una base de datos relacional.

La API de Spark SQL permite la conexión a las fuentes de origen, obteniendo así los datos y pasando a ser gestionados en memoria mediante Spark.

#### ¿Qué ventajas provee Spark SQL?
SQL Spark nos brinda soporte del lenguaje SQL a Spark, con el cual se facilita el manejo abstracto de DataFrames, entonces a través de esto el usuario puede trabajar con el DataFrame en un nivel de abstracción superior creando solicitudes a modos de consultas para que las busquedas y requerimientos sean mucho más fáciles mezclando comandos para análisis de grandes cantidades de datos de manera más sencilla. 
En si Spark SQL brinda: 
> * El importe de información realacional a través de archivos Parquet o tablas Hive.
> * Hacer consultas SQL en información importada y estructuras de datos abstractas existentes como RDD's.
> * Crear facilmente RDD's y transformarlos a tablas Hives y archivos Parquet.

***
## BIBLIOGRAFÍA

What is Spark SQL? (2020, 18 junio). Databricks. https://databricks.com/glossary/what-is-spark-sql

Graña, D. (2017, 28 abril). Apache Spark: Introducción a Spark Sql | | Future Bites. Future Bites. https://bites.futurespace.es/2017/04/28/apache-spark-introduccion-a-spark-sql/