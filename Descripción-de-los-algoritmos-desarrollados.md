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
* Breadcrumbing es


**Algorítmo Genético**
-
<p align="center"> 
<img src="">
</p>