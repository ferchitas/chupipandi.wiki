# Componente primero
## Temas relacionados

La vista, y el tacto.

##Idea

Este componente tratará el diseño de las posibles interfaces gráficas adaptadas para daltónicos.

##Propuesta de diseño

Este problema sera solucionado de la siguiente forma:

Los colores que un daltónico puede confundir o ver de la misma forma son el verde y rojo, amarillo y azul, aunque también se da el caso de que el individuo solo es capaz de diferenciar escalas de grises. Por tanto hemos diseñado una paleta de colores para cada uno de los posibles casos.

Inicialmente, es decir la primera vez que la aplicación es ejecutada, mostrará un test en el cual habrán 3 opciones, en cada una de las partes habrá un tema distinto aplicado a una captura obtenida de uno de los juegos, el usuario después de ver estas opciones decidirá cual es mas agradable. Comentar que el tema para usuarios normales era el mismo que el de escala de grises.

El cambio de tema no aparecerá solo inicialmente, también se podrá cambiar en ajustes.

## Implementación

Para implementarlo solo habrá que crear un conjunto de estilos distintos aplicárselo a la imagen y mas tarde añadir tres botones uno en cada una de las opciones.

# Complemento segundo
## Temas relacionados
 El oído y el tacto

## Idea

Este componente tratará el uso de lectura de textos para usuarios con baja capacidad visual.

## Propuesta de diseño

La aplicación leerá los textos que nos van apareciendo al igual que comenta en que ventana estamos o que juego hemos seleccionado. 
Por defecto estaría desactivado aunque después de realizar la prueba de daltonismo se mostrara la opción de activar este modo lectura; si se activa automáticamente cada vez que aparece un texto lo lee pero no solo eso en el caso de no quedar claro donde estamos o que hacer podemos remover el dispositivo para que de una explicación mas detallada de otros datos no comentados.

## Implementación

Para llevar a cabo esta opción nos apoyaremos en la librería TextToSpeech.

# Componente tercero
## Temas relacionados

Tacto, vista, mas concretamente relacionado con la compresión lectora de los usuarios y el tiempo necesario para el procesamiento del un texto.

## Idea

Este componente tratará las distintas opciones de como se puede mostrar un texto

## Propuesta de diseño

En un principio los textos que aparecen en el juego serán breves pero se dará la opción de agregar explicaciones mas extensas para ayudar a sordos. Sobre cualquier texto si se da doble toque aparecerá un nuevo texto, explicando mas detalladamente lo que hay que realizar.

## Implementación

Se utilizaran las opciones de textView

# Componente cuarto
## idea

vista, memoria y razonamiento

## Propuesta de diseño
La aplicación estará en varios idiomas los cuales cambiaran de forma automática dependiendo del idioma que tenga el usuario en su teléfono.

## Implementación

Habrá una carpeta values especial para cada idioma, dentro de ella tendremos un archivo String.xml en el que se encontrarán todas las cadenas utilizadas en la aplicación traducidas a su correspondiente idioma.

# Juegos

## El fantasma de la opera

### Temas relacionados

Vista, tacto y oído

### Idea

El juego consistirá en un conjunto de puertas y una habitacion para el fantasma. Uno de los jugadores tendrá el rol de fantasma y los demás el rol de humanos (monigotes de opera).

### Propuesta de diseño

Habrá una cuadricula de 3x3,en un instante dado por cada una de las puertas podrá aparecer uno de los humanos (el humano toca la puerta), entonces el fantasma tendrá que ir a asustar al humano desde su habitación (el usuario debe de arrastrar por la pantalla al fantasma hasta la puerta por la que ha aparecido el humano). Cuando el humano toca una de las puertas aparte de aparecer sonara un sonido especifico para cada una de las puertas Gana el humano que más veces haya aparecido o el fantasma que más personas haya asustado.

### Implementación

Aun por definir

## El compositor manco

### Temas relacionados

vista, oído y memoria

### Idea

Se mostraran un conjuntos de sonidos, y por turnos cada uno de los usuarios tiene que repetir todos los sonidos que han cogido sus compañeros anteriormente y añadir uno más a la secuencia. Al terminar la ronda sonaran todos. Un jugador pierde cuando se equivoca en seleccioanr uno de los sonidos, es decir no reliza la secuancia de forma correcta.

