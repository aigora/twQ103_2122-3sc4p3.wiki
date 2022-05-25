
3sc4p3 es un escape room virtual donde el jugador/jugadores están encerrados en la clase de química. Para poder salir de la universidad tienen que someterse a una serie de acertijos. En caso de elegir multijugador gana el que consiga el mayor número de puntos. Una pregunta acertada sin pista son +10ptos 👍  y con pista +5ptos 👎 .

**1-Descripción**

Al iniciar el juego, al usuario se le pregunta cuántos jugadores son y los nombres. Y a continuación sale el menu de inicio:

![](https://github.com/aigora/twQ103_2122-3sc4p3/blob/master/images/menu_de_inicio.jpg)

El juego consta de 9 acertijos, a continuación muestro uno de ellos:

![](https://github.com/aigora/twQ103_2122-3sc4p3/blob/master/images/acertijo1.jpg)
En el caso de que el primer jugador hubiera respondido mal, el turno se pasaría al siguiente jugador.

Finalmente, cuando acierta todos los acertijos el juego llega a su fin y se muestra el puntaje final:

![](https://github.com/aigora/twQ103_2122-3sc4p3/blob/c1ecb5016a21d49c6a0161a478d5b79092d0303b/images/puntaje%20final.jpg)

**2-Explicación del código**

    -Librerías:
<stdio.h> <stdlib.h> <windows.h> <stdbool.h> <string.h> <conio.h>---

    -Estructura:
 _struct game_
![](https://github.com/aigora/twQ103_2122-3sc4p3/blob/master/images/estructura%20game.jpg)

    -Funciones:
![](https://github.com/aigora/twQ103_2122-3sc4p3/blob/master/images/funciones_todas.jpg)

    -Las funciones principales son:
- void imprimir_enunciados: lee todos los ficheros de los acertijos
![](https://github.com/aigora/twQ103_2122-3sc4p3/blob/master/images/void%20imprimir_enunciados.jpg)

- void continuar: para pasar de nivel

![](https://github.com/aigora/twQ103_2122-3sc4p3/blob/master/images/void%20continuar.jpg)

- void quedeseahacer: le pregunta al jugador si elige pista o escribe la solucion.
![](https://github.com/aigora/twQ103_2122-3sc4p3/blob/master/images/void%20quedeseahacer.jpg)

- void menu:
![](https://github.com/aigora/twQ103_2122-3sc4p3/blob/master/images/void%20menu.jpg)

- void menu2:

![](https://github.com/aigora/twQ103_2122-3sc4p3/blob/master/images/void%20menu2.jpg)

    -Booleanos:
![](https://github.com/aigora/twQ103_2122-3sc4p3/blob/master/images/bool.jpg)

    -Bucle que mantiene el juego en marcha:
![](https://github.com/aigora/twQ103_2122-3sc4p3/blob/master/images/bucle.jpg)

    -Bucle puntaje:
![](https://github.com/aigora/twQ103_2122-3sc4p3/blob/master/images/bucle%20puntaje.jpg)
