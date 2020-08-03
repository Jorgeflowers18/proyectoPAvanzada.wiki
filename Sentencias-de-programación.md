En el presente apartado se revisará superficialmente algunas de las sentencias empleadas para el análisis del data-set.

***

### var / val

* `var`: Variable de referencia, se le pueden asignar diferentes objetos siempre que sea del mismo tipo de dato con el que fue declarado var

`var x = 1;`

`x: Int = 1 `

* `val`: Es una referencia constante por lo que no se puede asignar un nuevo objeto a un val que ya se ha asignado.

`var y = 1;`

`y: Int = 1 `  _El valor de y no podrá ser reasignado después._

### import

El emplear esta palabra reservada permite una o más clases de paquetes diferentes, en este caso finalizamos la sentencia con `._` para importar todas las clases de los paquetes especificados.

* `import org.apache.spark.sql.types._`
* `import sqlContext.implicits._`
* `import org.apache.spark.sql.functions._`