Problema original: https://onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&category=3&page=show_problem&problem=87

Durante la crisis energética de Nueva Zelanda (causada por una escases de lluvias), un plan de contigencia fue desarrollado para cortar la energía en el país de una manera sistemática y justa. 

El país fue dividido en N regiones (Auckland fue la región 1 y Wellington la 13).

Un número, `m` es elegido al azar.
La energía se cortará primero en la región 1 (el punto de inicio más justo) y luego en la m-ava región que le siga, envolviendo por sobre el 1 después de N, ignorando las regiones que ya han sido cortadas.

Por ejemplo si `N=17` y `m=5` la energía se cortará en las regiones en el siguiente orden:

`1,6,11,16,5,12,2,9,17,10,4,15,14,3,8,13,7`

El problema es que claramente es lo más justo cortar a Wellington al final (el cuartel central está ahí), así que, para un `N` dado, el número al azar debe ser elegido cuidadosamente para que la región 13 sea siempre la última región seleccionada.

Escribe un programa que lea la cantidad de regiones y determine el número `m` menor que asegure que Wellington (la región 13) pueda funcionar mientras hasta que se corte la energía al resto del país.


## Input 

El input consistirá en una serie de líneas, cada linea contiene el número de regiones `13 < N < 100`. El archivo terminará con una línea consistiendo de un único 0.

## Output 

El output consistirá en una serie de líneas, una para cada línea de input.
Cada línea tendrá el número `m` según el esquema anterior.

## Ejemplo de input

    17
    0

## Ejemplo de output

    7


