**Square**
-
Se desarrolla un nuevo de tipo de dato llamado Square, este posee distintos atributos en los cuales se almacenan datos deseados. Los Square son utilizados para generar la estructura dinamica Matrix, estos poseen 4 referencias las cuales son: colunmaPrevia, colunmaSiguiente, filaPrevia y filaSiguiente. Estas referencias o punteros se utilizan para enlazar los Squares entre si y generar la matriz. Los Square poseen su posición en "X" y en "Y" para así localizarlos. Cada square tiene asociado una entidad del juego ya sea un obstáculo, un tesoro, enemigo, camino libre o  el jugador.

![square](https://user-images.githubusercontent.com/26424509/87836353-00d1ae00-c84d-11ea-9174-5da72ae84a3d.png)


**Matrix**
-
Se desarrollo una nueva estructura de datos dinámica llamada Matrix, la cual es utilizada para representar el mapa del juego mediante el uso de Squares. En la matriz se ingresan los Squares y así se logra tener a acceso a estos. Esta estructura posee dos atributos Row y Cols los cuales definen el tamaño de la misma, también posee dos punteros head y tail, los cuales indican el inicio y el final de la matriz. Por medio de la matriz y sus squares se logra aplicar los algoritmos pathfinding, backtracing y breadcrumbing.
![matrix](https://user-images.githubusercontent.com/26424509/87836463-632aae80-c84d-11ea-8255-22ef7f798da9.png)


**Node**
-
Se desarrollo un tipo de dato llamado Node, este posee distintos atributos en los cuales se almacenan datos deseados. Los nodos se utilizan para generar la estructura dinamica LinkedList. Posee metodos para obtener los datos almacenados y para modificarlos. Cada nodo posee una data de tipo Square y dos referencias al siguiente y anterior nodo.

![node](https://user-images.githubusercontent.com/26424509/87836062-201c0b80-c84c-11ea-868c-34f98d483333.png)


**LinkedList**
-
Se desarrollo una estructura dinámica llamada lista enlazada, esta estructura es utilizada para ingresar los nodos creados. La LinkedList posee variedad de metodos que permiten agregar, eliminar, modificar u obtener informacion de los nodos. Posee un atributo size el cual es un int que guarda el tamaño de la list, posee dos punteros head y tail los cuales indican el inicio y el final de lista.

![linked](https://user-images.githubusercontent.com/26424509/87836134-53f73100-c84c-11ea-8b82-eb0bb4f29dc1.png)