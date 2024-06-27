# Welcome to the Particulas wiki!
## JavaScript 
Este script crea una animación de partículas en un elemento <canvas> utilizando la biblioteca anime.js. La animación se activa con un clic o toque en la pantalla, simulando fuegos artificiales.

Variables Globales
window.human: Variable booleana que indica si la animación fue activada por el usuario.
canvasEl: Elemento <canvas> en el documento con la clase fireworks.
ctx: Contexto 2D del canvas, utilizado para dibujar.
numberOfParticules: Número de partículas generadas en cada explosión.
pointerX, pointerY: Coordenadas del puntero del usuario (mouse o toque).
tap: Evento de entrada utilizado para activar la animación (touchstart o mousedown).
colors: Array de colores disponibles para las partículas.
Funciones
setCanvasSize():

Ajusta el tamaño del canvas para que coincida con la ventana del navegador y escala el contexto 2D.
updateCoords(e):

Actualiza las coordenadas del puntero basándose en el evento de entrada (mouse o toque).
setParticuleDirection(p):

Calcula la dirección y distancia en la que se moverá una partícula desde su posición inicial utilizando un ángulo aleatorio y un valor aleatorio de distancia.
createParticule(x, y):

Crea una nueva partícula con propiedades iniciales como posición, color y radio. También define su método draw para dibujar la partícula en el canvas.
createCircle(x, y):

Crea un círculo blanco que se expande y desvanece, simulando una explosión inicial. Define su método draw para dibujar el círculo en el canvas.
renderParticule(anim):

Dibuja todas las partículas animadas en cada frame de la animación.
animateParticules(x, y):

Crea y anima las partículas y el círculo de explosión en las coordenadas especificadas (x, y). Utiliza una línea de tiempo de anime.js para coordinar las animaciones de las partículas y el círculo.
render:

Objeto de anime.js que actualiza el canvas limpiando su contenido en cada frame.
Evento de tap:

Escucha el evento de tap (clic o toque) y activa la animación de partículas en las coordenadas del puntero.
Inicialización:

Llama a setCanvasSize() para ajustar el tamaño del canvas inicialmente y cuando se redimensiona la ventana.
Añade el evento de resize a la ventana para ajustar el tamaño del canvas dinámicamente.
Este script configura una animación interactiva de partículas en un canvas HTML5, proporcionando una experiencia visual de fuegos artificiales que responde a la entrada del usuario.