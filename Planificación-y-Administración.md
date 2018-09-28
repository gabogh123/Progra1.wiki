III. a. Features e Historias de Usuario

Para llevar a cabo el trabajo que debemos hacer, decidimos dividir el conjunto de tareas a realizar en features que consideramos que la versión final de la aplicación debe poseer, estos features a su vez están divididos en iteraciones y van ordenados en cuanto al valor que tienen para la aplicación y la frecuencia con la que serán utilizados:
El jugador quiere realizar una petición para jugar.
El cliente quiere conectarse al servidor por un socket.
El servidor recibe la petición e ingresa al jugador en una cola.
El servidor quiere verificar que hayan dos jugadores para iniciar el juego.
El servidor quiere escuchar las conexiones entrantes por un socket.
El jugador quiere dibujar segmentos de recta para unir los puntos por turno.
El jugador quiere formar figuras para generar puntos al unir segmentos.
La figura cambia de color para no ser utilizada nuevamente.
El jugador obtendrá puntos según la cantidad de segmentos por cada figura completada.
El servidor quiere enviar el estado de la malla cuando el cliente lo solicite (al soltar el mouse).
El cliente quiere enviar sus acciones al servidor para que se actualice.
El cliente quiere conocer en tiempo real el estado del juego.
El cliente quiere leer el archivo JSON para graficar lo que el servidor muestra en la malla.
Al terminar, se crea un nuevo juego y se toman los primeros jugadores de la cola.
El servidor indica a los jugadores cuando el juego termina.


***

III. c. Plan de Iteraciones

Primera Iteración
Duración aproximada: 2 semanas
	Para la primera iteración se iniciará a implementar el servidor empezando a conectar clientes a este por medio de sockets. El jugador podrá iniciar el juego para hacer una petición para participar de este. Este podrá dibujar segmentos de rectas entre puntos para unirlos mientras se turna con su contrincante. El servidor estará atento a las acciones que enviará el cliente para que se produzca una actualización. El estado de la malla será enviado cuando el cliente lo solicite, esto ocurrirá cuando se haya completado el segmento que desee el jugador, específicamente cuando suelte el mouse.	

Segunda Iteración
Duración aproximada: 1 semana
	Durante esta segunda iteración el servidor verificará que solo dos jugadores puedan estar en el juego para poder iniciarlo. Este podrá recibir peticiones de otros jugadores pero los ingresará en una cola. El jugador podrá generar figuras al unir segmentos para iniciar al generar puntos. El cliente podrá conocer el estado del juego en tiempo real.  Cuando se acaban los puntos, el juego termina, se da el ganador, estos jugadores salen de la cola  y los dos siguientes podrán iniciar un nuevo juego.

Tercera Iteración
Duración aproximada: 1 semana
	En la última iteración el jugador ganará puntos según la cantidad de segmentos por cada figura previamente formada. La figura cambiará de color y dentro de esta no se podrán generar más segmentos ni figuras. EL juego podrá leer através del cliente un archivo JSON para graficar lo que el servidor muestra en la malla. El servidor indicará a los jugadores cuando el juego termina para darle espacio a otros.

