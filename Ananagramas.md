Original: https://onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&category=3&page=show_problem&problem=92

Muchos fans de puzzles están acostumbrados a los anagramas -grupos de palabras con las mismas letras en distinto orden- por ejemplo OPTS, SPOT, STOP, POTS y POST. Algunas palabras, sin embargo no tienen este atributo, no importando como se arreglen sus letras no puedes formar otra palabra. Aquellas palabras son llamadas ananagramas, QUIZ es un ejemplo.

Obviamente esas definiciones dependen del dominio en que estén trabajando, se puede pensar que ATHENE es un ananagrama, aunque un químico podría salir rápidamente con ETHANE. Un posible dominio es todo el idioma inglés, puede esto puede llegar a algunos problemas. Uno podría restringir el dominio a, por ejemplo, música, en cuyo case SCALE se convierte en un anagrama relativo (LACES no está en el mismo dominio) pero NOTE no lo es porque puede producir TONE. 

Escriba un programa que pueda leer en el diccionario de un dominio restringido y determine los anagramas relativos.
Note que palabras de una sola letra son anagramas relativas ipso facto, pues no pueden ser reorganizadas en absoluto. El diccionario no tendrá más de 1000 palabras.

## Input

El input consistirá en una serie de líneas. Ninguna línea tendrá más de 80 caracteres, pero puede contener una cantidad cualquiera de palabras. Las palabras tendrán hasta 20 letras en mayúsculas o minúsculas y no se pasarán de una línea a otra. Espacios pueden aparecer libremente entre palabras y al menos un espacio separará palabras en una misma línea.
Nótese que las palabras que contienen las mismas letras pero distinta capitalización son considerados anagramas de cada uno.
El archivo estará terminao por una línea que consiste en un único `#`.

## Output

El output consistirá en una serie de líneas. Cada línea consistirá en una única palabra que es un anagrama relativo en el diccionario de entrada. Las palabras deben aparecer en órden lexicográfico (sensible a mayúsculas). Siempre habrá al menos un ananagrama relativo.


## Ejemplo de input

    ladder came tape soon leader acme RIDE lone Dreis peat
      ScAlE orb  eye  Rides dealer  NotE derail LaCeS  drIed
    noel dire Disk mace Rob dries
    #

## Ejemplo de output

    Disk
    NotE
    derail
    drIed
    eye
    ladder
    soon

Tiempo máximo de ejecución: 3 segundos






