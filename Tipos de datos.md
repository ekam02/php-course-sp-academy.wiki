# Tipos de datos

Los _tipos de datos_ se puede interpretar como etiquetas o denominaciones
entregadas a conjuntos de datos distinguibles. Por ejemplo, el superconjunto de
los números, el superconjunto de los caracteres, el conjunto de los valores
vacíos.

Entre los tipos de datos más conocidos en el mundo de la programación se
tienen:

- Numéricos
  - Integer *(enteros)*
  - Float *(reales)*
  - Double *(reales con precisión)*
- Cadenas de caracteres
  - Char *(letra o símbolo)*
  - String *(cadena de caracteres)*
- Booleanos
  - Bool *(usados en la álgebra de Boole)*
- Sin valor
  - Null *(sin valor)*
  - Undefined *(sin inicialización)*

Al ser PHP un lenguaje de programación de *tipado débil* el intérprete se
encargará de inferir en tiempo de ejecución el tipo de valor asignado a una
variable. Asi mismo, PHP es capaz de convertir un tipo de dato a otro, si el
nuevo valor asignado es de un tipo diferente al entregado inicialmente, o
dependiendo el contexto. Si se intenta realizar una operación matemática entre
un número guardado como _String_ y otro siendo un _Float_; el primer valor
String será convertido en un tipo Float para lograr completar la operación.

A continuación, se muestra un ejemplo de lo mencionado:

``` php
$var_1 = "50";  // string(2) "50"
$var_2 = 44;  // int(44)
$var_3 = $var_1 + $var_2  // int(94)
```
