**PathFinding A***
-
* Pathfinding es un algoritmo que busca encontrar el mejor camino de un punto a otro en mapas o laberintos representados digitalmente. Estos mapas por lo general son representados como una matriz en donde cada celda de la matriz es un nodo. Lo que busca Pathfinding es encontrar el camino de nodos mas rápido de un nodo a otro. 
* Basicamente la funcionalidad de pathfinding se resume en ir comparando todos los nodos para obtener el mejor camino, esta búsqueda de nodo por nodo y la comparacion entre estos genera gran consumo de memoria y tiempo, para resolver este problema se utiliza el algoritmo A*, este se hace cargo de decidir cuales son los mejores nodos agregando una heurística para guiar la búsqueda hacia el destino.
* Una heurística estima el costo mínimo desde un nodo al objetivo, A* agrega la heuristica H utilizando la formula F = G + H, en donde H(en este proyecto) es calculado utilizando el metodo Manhattan, el cual consiste en calcular el número total de nodos que se mueven horizontalmente y verticalmente para alcanzar el nodo objetivo del nodo actual, ignorando los movimientos diagonales, y los obstáculos que se puedan interponer. G es el costo del movimiento para ir desde cualquier punto inicial punto inicial A a cierto punto final B. F es la suma de G y H.
* Para obtener el camino mediante A* se utiliza una lista Open y una lista Close, en donde se van evaluando los nodos vecinos a partir del nodo de inicio, y para cada vecino se calcula el costo F y se toma el nodo con menor F, una vez tomado ese nodo se le asigna como padre el nodo del cual vinimos, y se repite el proceso. En la lista open se encuentran los nodos que aun no han sido evaluados y en la lista close se encuentran los nodos que ya se evaluaron y no se deben volver a evaluar. Al encontrar el nodo meta, se obtiene el camino mas corto recorriendo los padres desde el nodo meta.

![pathfinding](https://user-images.githubusercontent.com/26424509/87836571-b56bcf80-c84d-11ea-9852-2c6b4ad00e46.png)


**BackTracking**
-
* Backtracking es una estrategia para encontrar soluciones a problemas que satisfacen restricciones, este algoritmo es una busqueda en profundidad.
Durante la búsqueda, si se encuentra una alternativa incorrecta, la búsqueda retrocede hasta el paso anterior y toma la siguiente alternativa. Cuando se han terminado las posibilidades, se vuelve a la elección anterior y se toma la siguiente opción. De esta manera, se crea un árbol implícito, en el que cada nodo es un estado de la solución (solución parcial en el caso de nodos interiores o solución total en el caso de los nodos hoja). Este algoritmo es implementado por medio de recursividad.
* En el caso de este proyecto se utiliza Backtracking para encontrar un camino de un punto inicial a un punto final dentro de una matriz formada por nodos. Backtracking va eligiendo nodos de forma aleatoria a partir del nodo inicial hasta llegar al punto final, si al tomar un nodo se topa con algún obstáculo o no se llega a la solución, se elimina dicho nodo del camino, da un paso atrás y toma otro nodo aleatorio. Los nodos que fueron eliminados del camino y fueron recorridos sin presentar solucion son agregados a una lista de "visitados" para evitar que se vuelvan a evaluar. Este proceso se repite de forma recursiva hasta encontrar el nodo final o hasta evaluar todos los nodos sin encontrar solución.

![backtracking](https://user-images.githubusercontent.com/26424509/87836599-d2080780-c84d-11ea-9bff-9a501eea6ff3.png)


**Breadcrumbing**
-
* Breadcrumbing es un algoritmo que utiliza "migas de pan" para rastrear un objetivo. En este caso breadcrumb sera aplicado al jugador, el cual sera rastreado por un enemigo una vez que es localizado. Los pasos o nodos que realiza el jugador son guardados en una lista, estos nodos guardados son las "migas de pan" que va a ir siguiendo el enemigo hasta dar con el jugador o perderlo de vista.


**Algorítmo Genético**
-
* Un algorítmo genético es utilizado muchas veces para modelado de progreso basado en ciertos parametros definidos (función Fitness). De modo que se pueda apreciar un avance y eventualmente llegar al caso óptimo planteado o al menos uno muy cercano. Este algorítmo es muy configurable, pues el comportamiento del algorítmo depende de la función definida, misma que puede ser editada a conveniencia.
* En este proyecto un algorítmo genético fue utilizado para el modelado de progresión en el nivel de dificultad de los espectros a lo largo de los cuatro niveles a superar por el jugador. 

Con el fin de demostrar un progreso en las habilidades de los espectros se utilizaron las siguientes características:

> Rango de visión: Rango en el que un espectro puede detectar al jugador 

> Velocidad de persecución: Velocidad con la que un espectro se mueve en modo "persecución"

> Velocidad de búsqueda: Velocidad con la que un espectro se mueve en modo "búsqueda"

Estas tres características son tratadas como valores del `0` al `7`, pues el algorítmo trabaja con bits y el valor máximo que puede ser representado con `3` bits es el `7`.

Para la creación de la primera generación el algoritmo crea enemigos con características aleatorias no mayores a `2`

Como en el juego siempre existirán exactamente `3` espectros para cada nivel, entonces se crean `3` listas de espectros que funcionarán como poblaciones, estas poblaciones nunca interaccionan entre sí (Los individuos que se reproducen pertenecen siempre a la misma población).

Todo este algorítmo es manejado mediante una clase llamada **Breeder** *Criador en inglés.* Mismo que a su vez evalua la población y envía al mejor enemigo al templo.

Podemos decir entonces que a grandes rasgos el algorítmo funciona en `8` pasos:

1. Tras haber realizado un ciclo de juego se cruza la población de modo que se duplica.
2. Al momento del cruce se toman los números que representan las `3` características y se transforman a bits para formar los genes de los padres.
3. Se toma la primera y segunda mitad de ambos padres y se recombinan para formar dos individuos.
4. Luego de esto se evalua una probabilidad del `5%` de que ocurra una mutación (Se cambia un bit en los genes), así como una probabilidad del `3%` de que ocurra una inversión (se cambia una cadena de tres bits en los genes). 
5. Se evalua la població según el la funci+on Fitness definida (Suma de las tres características principales)
6. La mitad menos óptima es descartada, para que así el tamaño de la población permanezca constante.
7. El mejor individuo es enviado al templo.
8. El ciclo se repite.

*Nota: Al ser tres espectros por nivel el algoritmo es ejecutado tres veces en cada ciclo.*

