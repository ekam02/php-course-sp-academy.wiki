# Operadores lógicos

Los *Operadores Lógicos* son elementos usados para la evaluación de
*Expresiones*, confirmando si estas son verdaderas o falsas. Una Expresión
consta de al menos dos *Afirmaciones*, como podría ser *«Los seres humanos no
pueden vivir sin oxígeno»* o *«One-Punch Man tiene una frondosa cabellera»*.
Una *Afirmación* no es mas que una oración que puede contener una verdad o una
falsedad.

La evaluación de expresiones se pueden reducir a las *tablas de verdad*; las
cuales operan sobre expresiones de dos afirmaciones. PHP usa los operadores
`and` y `or` para las tablas de verdad 'y' y 'o' respectivamente.

## *Tabla de verdad 'y' (`and`)*

Use el operador `and` para comprobar, sí ambas afirmaciones en una expresión
son verdad toda la expresión es verdad, pero sí una de las afirmaciones es
falsa toda la expresión es falsa.

| Valor   | Operador | Valor   | Resultado |
|:-------:|:--------:|:-------:|:---------:|
| `true`  | `and`    | `true`  | `true`    |
| `true`  | `and`    | `false` | `false`   |
| `false` | `and`    | `true`  | `false`   |
| `false` | `and`    | `false` | `false`   |

## *Tabla de verdad 'o' (`or`)*

Use el operador `or` para comprobar, sí al menos una de las afirmaciones en una
expresión es verdad toda la expresión es verdad, pero sí ambas afirmaciones son
falsas toda la expresión es falsa.

| Valor   | Operador | Valor   | Resultado |
|:-------:|:--------:|:-------:|:---------:|
| `true`  | `or`     | `true`  | `true`    |
| `true`  | `or`     | `false` | `true`    |
| `false` | `or`     | `true`  | `true`    |
| `false` | `or`     | `false` | `false`   |

PHP también soporta los operadores `&&` y `||` para las evaluaciones 'y' y 'o'
respectivamente.

## *Tabla de verdad 'y' (`&&`)*

| Valor   | Operador | Valor   | Resultado |
|:-------:|:--------:|:-------:|:---------:|
| `true`  | `&&`     | `true`  | `true`    |
| `true`  | `&&`     | `false` | `false`   |
| `false` | `&&`     | `true`  | `false`   |
| `false` | `&&`     | `false` | `false`   |

## *Tabla de verdad 'o' (`||`)*

| Valor   | Operador | Valor   | Resultado |
|:-------:|:--------:|:-------:|:---------:|
| `true`  | `\|\|`   | `true`  | `true`    |
| `true`  | `\|\|`   | `false` | `true`    |
| `false` | `\|\|`   | `true`  | `true`    |
| `false` | `\|\|`   | `false` | `false`   |

## *Operador de negación (`not`)*

Para negar o invertir el valor de una afirmación se usa el operador 'no' (`!`).

| Operador | Valor   | Resultado |
|:--------:|:-------:|:---------:|
| `!`      | `true`  | `false`   |
| `!`      | `false` | `true`    |
