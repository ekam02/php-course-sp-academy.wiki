# Casting

El _Casting_ es la manera de indicar al interprete de PHP para forzar el cambio
de un tipo de dato a otro deseado. Se puede acceder a esta utilidad
anteponiendo el *tipo de dato* entre paréntesis antes de un valor o una
variable al momento de la asignación o inicialización.

Las siguientes definiciones ayudan a forzar el cambio de tipos en PHP:

|     Casting | *Efecto*                           |
|:-----------:|:-----------------------------------|
|   `(array)` | *Fuerza al tipo arreglo*           |
|    `(bool)` | *Fuerza al tipo booleano*          |
| `(boolean)` | *Fuerza al tipo booleano*          |
|  `(double)` | *Fuerza al tipo 'punto flotante'*  |
|   `(float)` | *Fuerza al tipo 'punto flotante'*  |
|     `(int)` | *Fuerza al tipo entero*            |
| `(integer)` | *Fuerza al tipo entero*            |
|  `(object)` | *Fuerza al tipo objeto*            |
|  `(string)` | *Fuerza al tipo 'cadena de texto'* |

A continuación, se muestra un par de ejemplos de lo mencionado:

``` php
$var_3 = "5";  // string(1) "5"
$var_4 = (int) $var_3;  // int(5)
```

``` php
$flag = 1;  // int(1)
$flag = (bool) $flag;  // bool(true)
```
