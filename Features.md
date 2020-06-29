### Temática de templo
* Reunir texturas con temática de templo
* Buscar modelos que calcen en el templo
* Incluir estéticos para el templo
### Interfaz
* Crear escenarios para cada nivel del juego
* Definir controles con los que se va a interactuar en el juego
* Crear entidades que representen a los enemigos
* Crear entidad que represente al jugador
* Crear entidades que representen los objetos del juego
* Crear entidades que representen los obstáculos del juego
### Juego en la red
* Crear servidor que se conecta por medio de sockets.
* El servidor es programado en c++.
* El servidor manipula toda la información que necesite el juego.
### Minimapa
* Obtener posiciones de los enemigos, jugador, obstáculos y objetos en la matriz
* Graficar matriz
* Graficar obstáculos
* Graficar objetos
* Graficar y actualizar constantemente las posiciones de enemigos y jugador
### HUD
* Obtener información necesaria para el HUD
* Graficar corazones restantes
* Graficar el puntaje del jugador
* Graficar contador de tesoros
### Cámara centrada en personaje
* Obtener posición del jugador
* Usar posición del jugador para posicionar la cámara encima de él
* Suavizar movimiento de la cámara
### Interfaz pequeña en servidor
* Definir prints cuando se realicen procesos importantes
* Definir prints con una matriz básica y los algoritmos realizados en ella
### Información de jugador
* Crear variable global puntaje para ser modificada en cualquier momento
* Crear variable global puntaje para ser modificada en cualquier momento
* Definir métodos que modifiquen el puntaje
* Definir métodos para modificar la cantidad de corazones que posee el jugador.
* Enviar puntaje al cliente cada vez que sea modificado
* Enviar corazones del jugador al cliente cada vez que sean modificados
### Movimiento de jugador
* Definir límites en los que el jugador no se pueda mover 
* Manejar colisiones con obstáculos
* Definir métodos de movimiento en 8 sentidos
### Espada y escudo
* Crear método atacar
* Crear método defender
* Enviar daño al enemigo impactado
* Bloquear daño al defender
### Patrullaje de Espectros
* Definir una ruta de patrullaje simple
* Actualizar posiciones mientras patrullan
* Enviar posiciones al cliente
### Rango de visión de Espectros 
* Al perseguir usan Bread-crumbing y aumentan su velocidad 
* Pueden volver a su posición original usan Backtracking
* Si se alertan por otro espectro, usan A* para perseguir al jugador
### Punto débil de Espectros
* Definir orientación del punto débil
* Asignar condicional si el punto fue impactado o no
* Eliminar espectro si fue impactado
* Reaccionar espectro si no fue impactado
### Tipos de Espectros
* Crear espectro Simple
* Crear espectro Gris, con nada en especial
* Crear espectro Rojo, con una espada de Fuego que le permite iluminar lugares oscuros y lanza bolas de fuego que al impactar el jugador pierde una vida.
* Crear espectro Azul. Estos se teletransportan cerca de un espectro u Ojo Espectral.
### Zonas seguras 
* Definir sección segura en el mapa
* Definir límites para los espectros en esta zona
* Definir bandera para indicarle a los espectros que se deben devolver
### Niveles distintos
* Trampas. Ejemplo púas, Llamas, Espacios Vacíos donde caerse, piso falso, paredes falsas, etc.
* Piso 1: 3 enemigos ‘espectro gris’ y 4 ‘jarrones’.
* Piso 2: 3 enemigos ‘espectro rojos’’ , 4 ‘jarrones’, el cuarto a oscuras y con antorchas,
* Piso 3: 3 enemigos ‘espectro azules, 4 ‘jarrones’ y ojos espectrales 
* Piso 4: 1 espectro gris’,1 ‘espectro rojo, 1 espectro azul, muchas trampas.
### Jefe final
* Definir la estructura del último piso
* Definir el tamaño del jefe final
* Definir movimientos asignados al jefe final
* Definir vida del jefe final
### Mejorar Espectros
* Definir parámetros con los que se evaluará la eficiencia del algoritmo genético
* Velocidad de Ruta 
* Velocidad de Persecución
* Radio o Distancia de Visión
* Definir la cantidad de iteraciones necesaria para que la mejora de los espectros sea notoria.
* Insertar a los nuevos espectros mejorados a la población.
### Objetos de Beneficio
* Jarrones 
  * Definir el espacio de interacción con el jugador
  * Crear método de destrucción
  * Asignar el la vida necesaria al jugador
* Tesoros
  * Definir espacio de interacción con el jugador
  * Asignar tesoro aleatorio dentro de cada cofre
  * Definir dinámica de los tesoros
  * Otorgar puntos al jugador
  * Aumentar el contador de tesoros
### Trampas
* Asignar identificadores de entidades especiales
* Asignar condicional si otra identidad se ubica en la misma posición
* Enviar posiciones al cliente.
### Enemigos Simples
* Ojo espectral
  * Definir rango de visión del ojo espectral
  * Llamar a métodos de espectros para ser alertados
  * Definir espacio en el que pueden ser dañados
* Ratones
  * Definir movimiento
  * Definir frecuencia de movimiento
  * Definir rango en que asustan a Espectros
* ChuChu
  * Investigar acerca del algoritmo Bresenham
  * Definir orientación del enemigo
  * Definir comportamiento del enemigo
  * Aplicar algoritmos de Bresenham en su rango de visión
  * Crear método de detección del jugador.
  * Definir dinámica tras la detección del jugador

