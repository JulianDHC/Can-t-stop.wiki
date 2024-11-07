Juego Can´t Stop

Descripción:
Los jugadores deben probar su suerte con los dados y elegir combinaciones tácticamente para cerrar tres columnas. El tablero tiene una columna para cada posible total de dos dados de seis caras, pero el número de espacios en cada columna varía: cuanto más probable sea un total, más espacios en esa columna y más tiradas se necesitan para completar. En su turno, un jugador lanza cuatro dados y los organiza en dúos: 1 4 5 6 puede convertirse en 1+4 y 5+6 para 5 y 11, 1+5 y 4+6 para 6 y 10, o 1+6 y 4+5 para 7 y 9. El jugador coloca o avanza marcadores de progreso en la(s) columna(s) abierta(s) asociada(s) con los totales elegidos, luego elige si tira de nuevo o finaliza su turno y reemplaza los marcadores de progreso con marcadores de su color. Un jugador solo puede avanzar tres columnas diferentes en un turno y no puede avanzar una columna que cualquier jugador haya cerrado al llegar al espacio final; si una tirada no da como resultado ninguna jugada legal, el turno termina con la pérdida del progreso de ese turno.

# Creación del tablero:
![Captura de pantalla 2024-11-07 141506](https://github.com/user-attachments/assets/a67c4a8b-ef85-444f-9b11-648803847854)

![Captura de pantalla 2024-11-07 142009](https://github.com/user-attachments/assets/28c8ff3f-7bb6-44a4-952b-d13514fdc859)

Para definir la forma del tablero decidimos crear 4 celdas para cada posición del tablero. Ya que los jugadores rondan entre 2 y 4 cada que algún jugador se posicione sobre el tablero una celda (según corresponda) cambiará y se tornará del color que esté pre-definido para ese jugador.

![Captura de pantalla 2024-11-07 141558](https://github.com/user-attachments/assets/5d414178-4ae0-4b03-a3d6-26c2daec177f)

# Información de jugadores:
Para los jugadores se creó una clase en la que se solicita la cantidad de personas que participará y el nombre respectivamente de cada uno.

![Captura de pantalla 2024-11-07 142130](https://github.com/user-attachments/assets/7559db7c-37c0-4d2d-9882-7f425ed139c3)

Según la cantidad de jugadores se determinan los turnos, por tanto esta parte es fundamental para el desarrollo del juego.

![Captura de pantalla 2024-11-07 142144](https://github.com/user-attachments/assets/eb1c976c-091a-4d89-b110-be9439e32904)

# Funcionalidad del dado:
Para este componente usamos funciones que permiten aleatorizar los números del 1 al 6. Luego se guardan en un vector y a partir de este, el jugador elegirá una pareja de dados para dar continuidad a su turno. Es decir, de forma automática se muestran 4 valores aleatorios al jugador para su elección.

![Captura de pantalla 2024-11-07 142629](https://github.com/user-attachments/assets/0bd07457-50cc-4ba9-9a98-eca036f645e6)

![Captura de pantalla 2024-11-07 142709](https://github.com/user-attachments/assets/1b6370b2-7832-4123-8d7c-1c3e9e68758f)

# Desarrollo del juego:
Luego de pedir los datos correspondientes de cada clase se da inicio al juego.
A través de varios métodos y validaciones, el jugador elige dos parejas de dados y estos de forma automática se modifican en las celdas de cada posición del tablero. 
Así mismo, cuando se quiere avanzar una ficha, se modifica la posición siguiente y la anterior es modificada nuevamente a su valor inicial (sin ficha).
Luego de la insercción de ficha, se le pregunta al jugador si desea dar continuidad a su turno. 

![Captura de pantalla 2024-11-07 142858](https://github.com/user-attachments/assets/08f88394-b795-4424-bc50-7bd538a552bc)

Cuando el jugador elije dos parejas de dados que no corresponden a las columnas donde se ubican sus fichas, de forma inmediata le lanza una advertencia y finaliza su turno.

![Captura de pantalla 2024-11-07 143307](https://github.com/user-attachments/assets/69569529-457f-44cd-9740-dfd9402cbdcd)

Luego, se le da paso al jugador 2 con su respectivo color y espacio de celda. Este jugador repite el mismo proceso del 1 hasta finalizar su turno.

![Captura de pantalla 2024-11-07 143500](https://github.com/user-attachments/assets/f600a554-f9c0-49a2-8e81-c65381f5b4c9)

Para finalizar, cuando se llega al final de la columna, todas las fichas en esta columna se eliminan y se impide el paso nuevamente por ella.

![Captura de pantalla 2024-11-07 143710](https://github.com/user-attachments/assets/10ca6cc3-f9f5-4c2d-8cfa-42a77c94708c)

Si nos fijamos, al inicio el jugador rojo tenía una ficha en la columna 9; sin embargo, como el amarillo llegó al final, su ficha fue borrrada.
Así continúa el juego hasta que 3 de sus fichas lleguen al final.









