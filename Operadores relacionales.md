# Operadores relacionales

Son usados en PHP para la comparación entre valores

| Operador | Descripción         |
|:--------:|:--------------------|
| `==`     | *Igual a*           |
| `===`    | *Idéntico a*        |
| `!=`     | *Diferente de*      |
| `<>`     | *Diferente de*      |
| `!==`    | *No idéntico a*     |
| `>`      | *Mayor que*         |
| `>=`     | *Mayor o igual que* |
| `<`      | *Menor que*         |
| `<=`     | *Menor o igual que* |
| `<=>`    | *Nave espacial*     |
| `??`     | *Fusión de null*    |

``` php
/** 
 * devuelve 'true' si $a es igual a $b después de la manipulación de tipos.
 */
$a == $b
```

``` php
/** 
 * devuelve 'true' si $a es igual a $b, y son del mismo tipo.
 */
$a === $b  
```

``` php
/** 
 * devuelve 'true' si $a no es igual a $b después de la manipulación de tipos.
 */
$a != $b  
```

``` php
/** 
 * devuelve 'true' si $a no es igual a $b después de la manipulación de tipos.
 */
$a <> $b  
```

``` php
/** 
 * devuelve 'true' si $a no es igual a $b, o si no son del mismo tipo.
 */
$a !== $b  
```

``` php
/** 
 * devuelve 'true' si $a es estrictamente menor que $b.
 */
$a < $b
```

``` php
/** 
 * devuelve 'true' si $a es estrictamente mayor que $b.
 */
$a > $b
```

``` php
/** 
 * devuelve 'true' si $a es menor o igual que $b.
 */
$a <= $b
```

``` php
/** 
 * devuelve 'true' $a es mayor o igual que $b.
 */
$a >= $b
```

``` php
/** 
 * Un integer menor que, igual a, o mayor que cero cuando $a es respectivamente
 * menor que, igual a, o mayor que $b.
 */
$a <=> $b

echo 20 <=> 30;  // -1
echo 25 <=> 25;  // 0
echo 33 <=> 12;  // 1
```

``` php
/** 
 * El primer operando de izquierda a derecha que exista y no sea null. null si
 * no hay valores definidos y no son null.
 */
$a ?? $b ?? $c

$edad_1 = 28;  // apunta al valor 28
$edad_2;  // apunta a null
echo $edad_1 ?? $edad_2;  // toma la variable que tiene valor y lo imprime : 28
```
