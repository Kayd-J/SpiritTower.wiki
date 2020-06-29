### Cliente
* Yo como usuario  quiero un juego de aventuras en un templo para hacer al juego atractivo.
* Yo como usuario quiero que el juego funcione en la red para para no depender mucho del procesamiento local.
* Yo como usuario quiero un minimapa se actualice constantemente para ubicar mejor al jugador.
* Yo como usuario quiero que se actualice constantemente la información del HUD para mantener informado al jugador. 
Yo como usuario quiero que la cámara está centrada en el personaje para que se más cómodo jugar.
### Servidor
* Yo como usuario quiero que el servidor tenga una interfaz pequeña donde se muestre lo que está pasando en el juego para asegurarse de que todo funciona como debería

### Jugador
* Yo como usuario quiero que el jugador tenga una cantidad de corazones y puntaje asignado para que tenga una meta a cumplir.
* Yo como usuario quiero que el jugador se pueda mover en ambos ejes a la vez para añadir movilidad al jugador
* Yo como usuario quiero que el jugador tenga dos objetos, una espada y un escudo para que pueda atacar y defenderse respectivamente
### Espectros
* Yo como usuario quiero Espectros con una ruta de patrullaje predeterminada para añadir dificultad al juego.
* Yo como usuario quiero que los Espectro detecten al jugador en un rango de visión y lo sigan para hacer el juego más desafiante.
* Yo como usuario quiero que los Espectros se devuelvan a su posición original tras haber perdido al jugador para darle una oportunidad de escape.
* Yo como usuario quiero que los Espectros tengan un punto débil en la espalda para poder ser eliminados.
* Yo como usuario quiero que los Espectros se alerten al ser golpeados en otras partes que no sean la espalda para castigar al jugador si se equivoca. 
* Yo como usuario quiero diferentes tipos de Espectros para añadir diversidad al juego.
### Zona segura
* Yo como usuario quiero que existan zonas seguras en donde no puedo ser atacado ni visto por los enemigos	
### Templo
* Yo como usuario quiero 5 niveles distintos, para hacer el juego más interesante.
* Yo como usuario quiero que en el último nivel haya un jefe final para que el juego termine de una forma emocionante.
* Yo como usuario, quiero usar escaleras, para así visualizar donde es el cambio de nivel.
* Yo como usuario, quiero que en cada nivel hallan 3 cofres y 4 enemigos simples, para tener un mínimo de entidades con las cuales interactuar.
* Yo como usuario, quiero que al finalizar un piso, los espectros sean mejorados en el siguiente nivel, para dar dificultad al juego
### Objetos
* Yo como usuario quiero que existan Jarrones que al ser golpeados suelten corazones para darle una oportunidad de curarse al jugador.. 
* Yo como usuario quiero que existan cofres que al ser abiertos brindan tesoros para hacer más interesante el juego.
### Enemigos Simples
* Yo como programador, quiero una entidad ojo espectral, el cual va estar quieto, sin hacer daño, pero si tiene visión, para alertar a los enemigos.
* Yo como programador quiero un entidad ratón, que se muevan de manera aleatoria, atemorizando a los espectros, para así paralizarlos del miedo.
* Yo como programador quiero una entidad ChuChu, que busque al jugador por medio de bresenham, para así perseguir al usuario

#Features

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

