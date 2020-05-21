# Game of Sorts
***
**CE 1103 | Algoritmos y estructuras de Datos | <br>**
**Segundo Semestre 2018 <br>**
**Esteban Alvarado,
Pablo Ulate,
Tatiana Mora,
Keyner Gomez.**

***
<p align="center">
  <img width="900" height="300" src="https://media.giphy.com/media/HvnFZzzVavfck/giphy.gif">
</p>

# Descripción del Proyecto
_Game of Sorts_ es un juego side scroller, inspirado en los juegos arcade como space invaders. En este el jugador maneja a un caballero medieval montado en un grifo que
vuela durante todo el juego. El grifo se puede mover hacia cualquier dirección, pero el juego avanza
únicamente hacia la derecha. El grifo escupe fuego que puede utilizarse para
atacar a los enemigos.

<p align="center">
  <img src="https://media.giphy.com/media/11v0bBwGjkiLio/giphy.gif">
</p>

Los enemigos son oleadas de **dragones** pequeños que aparecen al estilo de **space invaders**. Los
dragones lanzan fuego hacia la izquierda tratando de derribar al caballero. Los dragones avanzan
hacia la izquierda. **Si más de 3 dragones logran esquivar al caballero, el jugador pierde la partida**.

Los dragones tienen diferentes características, como un nombre, edad, rango en el ejército y un padre. 
Conforme el nivel avanza, se incluyen más dragones en la oleada. La oleada inicial empieza con
100 dragones y cada nivel aumenta la oleada anterior en 20%.

Los dragones son muy inteligentes. Cuando el jugador derriba a un dragón, la oleada cambia de
alineación:<br>
* Selection sort por edad.
* Insertion sort por velocidad.
* Quick Sort por edad.
* Árbol binario por familias.
* Árbol AVL por edades.
Estos algoritmos son seleccionados de manera aleatoria.

> **Feature**<br> 
> _En todo momento, el jugador puede ver un **árbol B** con todos los dragones de la oleada ordenado
> por nombre. Este árbol se mantiene actualizado según los dragones de la oleada. Es decir, si un
> dragón muere, se debe actualizar adecuadamente aplicando las reglas de árboles B._

El juego es cliente servidor. El único propósito del servidor es generar y ordenar las oleadas. El
servidor provee un **REST API** que se ejecuta en **WebSphere Application Server Liberty.** 
El juego de acuerdo al flujo de juego solicitará un **@PUSH** al Servidor una nueva oleada de dragones,así mismo, cuando
se necesite ordenar la oleada envía un **@PUT** al rest api para que ordene de manera aleatoria la oleada, el cliente también notifica al Servidor mediante **@DELETE** los dragones que han muerto para que sean eliminados de la lista.

<p align="center">
  <img width="540" height="300" src="https://github.com/estalvgs1999/calendario---Devcode/blob/master/rest%20api.png">
</p>

***
**NOTA:**<br>
El juego tiene un log de eventos que muestra todo lo que está ocurriendo. Debe utilizar un logger
como Logback para registrar todos los eventos y mostrarlos en pantalla. De igual forma el server
tiene un log de eventos (en la consola del server) que muestra todos los ordenamientos resultantes
y toda la actividad del mismo.

