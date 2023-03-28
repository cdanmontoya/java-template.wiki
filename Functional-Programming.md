# Programación funcional

## Inmutabilidad
Manejar estructuras de datos mutables puede conducir a bugs, inconsistencias y comportamientos no deseados en nuestras implementaciones. Por ejemplo, la lista por defecto de Java es mutable, y si la pasamos por referencia y la modificamos en otro método, vamos a alterarla "globalmente", por esto decidí utilizar las colecciones inmutables de [Guava](https://github.com/google/guava). Se puede complementar con los streams, ya que cada paso del stream devuelve una nueva instancia de la colección.


# Bibliografía
* [Grokking Functional Programming](https://www.manning.com/books/grokking-functional-programming)