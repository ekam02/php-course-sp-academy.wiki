# Constantes y Variables

Las variables y las constantes son estructuras que guardan valores necesarios
para el funcionamiento del programa.

Sin embargo, las variables se declaran anteponiendo el signo `$` (peso o dólar)
al nombre de estas, y se inicializan entregando un valor luego de poner el
operador de asignación `=`.

``` PHP
$variable_1 = 99;
$variable_2 = 15;
echo $variable_1 + $variable_2;  // int(114)
```

Las variables pueden cambiar su valor durante el tiempo de ejecución del
programa. Por ejemplo, pasando de guardar un número a guardar una cadena de
caracteres.

``` PHP
$variable_3 = 50;
echo $variable_3;  // int(50)
$variable_3 = "Andrés";
echo $variable_3;  // string(6) "Andrés"
```

Las constantes se declaran con la función `define()`; esta función recibe por
argumento dos valores separados por una coma (`,`), siendo el primero el nombre
de la constante encerrado entre comillas dobles, y el segundo, el valor de
esta. Por convención se espera que el nombre sea en mayúsculas.

``` PHP
define("NUMERO_E", 2.7183);
echo NUMERO_E;  // float(2.7183)
```

A partir de la version 5.3.0 para definir una constante se puede utilizar la
palabra reservada `const` seguido de el nombre de la constante.

``` php
const NUMERO_PI = 3.1416;
echo NUMERO_PI;  // float(3.1416)
```

Para usar las constantes, no hay necesidad de anteponer el signo `$`.
