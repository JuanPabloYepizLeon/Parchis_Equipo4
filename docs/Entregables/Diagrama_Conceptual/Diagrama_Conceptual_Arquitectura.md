# Vista lógica: diagrama conceptual de la arquitectura

**Proyecto:** Parchís en red para 2 a 4 jugadores
**Equipo:** Equipo 4
**Materia:** Arquitectura de Software
**Estilo arquitectónico asignado:** Arquitectura Orientada a Servicios (SOA)

---

## 1. Propósito del documento

Este documento presenta el modelo conceptual de la arquitectura del Parchís. El modelo es de **alto nivel de abstracción**: muestra las partes principales del sistema, el papel que cumple cada una dentro del estilo SOA y cómo se comunican. No muestra clases, métodos ni detalles de programación. Esos detalles pertenecen a las vistas de diseño.

Al final se explican las decisiones que se tomaron para adaptar el estilo al juego.

## 2. El estilo asignado: SOA en pocas palabras

En una Arquitectura Orientada a Servicios el sistema se organiza en **servicios**. Un servicio es una función completa del negocio que se puede pedir sin saber cómo está hecha por dentro. El estilo tiene estas piezas:

| Pieza de SOA | Qué es |
|---|---|
| **Consumidor de servicios** | Quien pide los servicios. No resuelve reglas por su cuenta. |
| **Proveedor de servicios** | Quien ofrece y ejecuta los servicios. Guarda la información oficial. |
| **Servicio** | Grupo de operaciones con una misma responsabilidad del negocio. |
| **Contrato** | Acuerdo de qué se puede pedir, con qué datos, qué se responde y qué errores existen. |
| **Mensajes** | Peticiones, respuestas y avisos con un formato acordado. |
| **Bus o enrutador** | Intermediario que entrega cada petición al servicio correcto. |
| **Catálogo** | Lista de servicios disponibles que el consumidor puede consultar. |

La relación siempre sigue el mismo camino: el consumidor pide, el contrato define cómo se pide, el mensaje lleva la petición, el enrutador la entrega y el servicio la resuelve.

## 3. Diagrama conceptual

![Diagrama conceptual de la arquitectura](img/Diagrama_conceptual_de_la_arquitectura.png)

Diagrama conceptual de la arquitectura del Parchís (estilo SOA). Fuente: modelo StarUML `Proyecto_Parchis_Equipo4.mdj`, paquete "Vista Lógica / Arquitectura conceptual (SOA)", diagrama "Diagrama conceptual de la arquitectura".

### Cómo leer el diagrama

- **Bloques grandes:** son las cuatro partes del estilo. A la izquierda, el consumidor; al centro, el canal de mensajes; a la derecha, el proveedor; abajo, el contrato que todos comparten.
- **Estereotipos entre « »:** indican el papel que cumple cada bloque o elemento dentro de SOA, por ejemplo «consumidor de servicios», «bus de servicios» o «servicio».
- **Flechas punteadas:** indican que una parte usa o depende de otra. Su etiqueta dice cómo (usa, entrega, notifica, guarda).
- **Números 1 a 4:** marcan el orden de una interacción típica entre un jugador y el servidor.

## 4. Bloques del diagrama y su rol en SOA

| Bloque | Rol en SOA | Qué hace en el Parchís |
|---|---|---|
| **Aplicación del Jugador** «consumidor de servicios» | Pide los servicios y muestra los resultados. No decide reglas. | Es el programa de cada jugador; hay una por jugador (de 2 a 4). Muestra las pantallas, convierte cada acción del jugador en una petición y dibuja el tablero con la copia de la partida que recibe. |
| **Canal de mensajes** «mensajes» | Transporta la comunicación entre consumidor y proveedor. | Conexiones TCP dentro de la red local. Cada mensaje es un texto JSON en una línea. |
| **Servidor** «proveedor de servicios» | Ofrece y ejecuta los servicios. Es la única fuente oficial del estado. | Corre en la computadora del jugador que crea la partida (el anfitrión). Aplica las reglas del Parchís y avisa a todos cuando la partida cambia. |
| **Contrato de servicios** «contrato» | Acuerdo compartido por todas las partes. | Define los nombres de servicios y acciones, los datos que se envían, los eventos, los errores y el formato y la versión del mensaje. |

### 4.1 Aplicación del Jugador (consumidor)

| Elemento | Responsabilidad |
|---|---|
| Presentación | Pantallas del juego: inicio, registro, configurar partida, unirse, sala de espera y tablero. |
| Control de casos de uso | Atiende cada caso de uso: registrarse, configurar, solicitar unirse, iniciar partida, ejercer turno y abandonar. |
| Proxy de servicios | Representa al servidor dentro de la aplicación. Convierte cada acción del jugador en una petición. |
| Réplica de la partida | Copia local, de solo lectura, de la partida. Se actualiza con cada evento y avisa al control para refrescar la pantalla. |
| Gestor de sesión | Maneja la conexión, sabe si el jugador es anfitrión y recupera la partida si se cae la red. |

### 4.2 Canal de mensajes

| Mensaje | Dirección | Para qué sirve |
|---|---|---|
| Petición | Jugador → Servidor | Pide una acción de un servicio (servicio + acción + datos). |
| Respuesta | Servidor → jugador que preguntó | Devuelve el resultado (OK) o un error. |
| Evento | Servidor → todos los jugadores | Avisa que la partida cambió y lleva la copia completa de la partida. |
| Latido | Servidor → todos los jugadores, cada 5 segundos | Mantiene viva la conexión. Si un jugador pasa 15 segundos sin recibir nada, da la conexión por caída. |

### 4.3 Servidor (proveedor)

| Elemento | Rol | Responsabilidad |
|---|---|---|
| Enrutador de servicios | «bus de servicios» | Recibe cada petición y la entrega al servicio que corresponde. |
| Sistema | «servicio» | Comprobar la conexión (ping) y describir el catálogo de servicios. |
| Partida | «servicio» | Crear la partida, unirse, iniciarla y consultar su estado. |
| Jugador | «servicio» | Registrarse, marcarse como listo, abandonar y reanudar tras una reconexión. |
| Turno | «servicio» | Lanzar el dado y mover fichas. |
| Lógica del juego | - | Partida, tablero, fichas, dado y reglas del Parchís. |
| Publicador de eventos | - | Se entera de cada cambio de la partida y lo difunde a todos los jugadores. |
| Estado de la partida | - | Guarda la única partida del servidor, compartida por los servicios. |

## 5. Cómo se relacionan las partes

Los números del diagrama describen una interacción típica, por ejemplo cuando un jugador mueve una ficha:

- **1. Pide.** El proxy de servicios de la aplicación del jugador envía una **petición** por el canal de mensajes.
- **2. Entrega.** El enrutador de servicios recibe la petición y la entrega al servicio indicado (en este caso, Turno). El servicio usa la lógica del juego, que aplica las reglas.
- **3. Responde.** El servidor envía una **respuesta** solo al jugador que hizo la petición: OK o el motivo del error.
- **4. Avisa a todos.** Como la partida cambió, la lógica del juego notifica al publicador, y este envía un **evento** a todos los jugadores. Cada aplicación reemplaza su réplica y redibuja su tablero sin tener que preguntar.

Aparte de esta interacción, el servidor envía un **latido** a todos los jugadores cada 5 segundos («cada 5 s»). El gestor de sesión de cada aplicación lo usa para saber que la conexión sigue viva y, si deja de llegar, detecta la caída e inicia la recuperación de la partida («detecta caída»).

Las tres partes (aplicación, canal y servidor) usan el mismo **contrato de servicios**, por eso pueden entenderse sin conocerse por dentro.

## 6. Decisiones tomadas y su justificación

- **Tres bloques separados más un contrato común.**
   - Decisión: dibujar al consumidor, el canal de mensajes y el proveedor como bloques separados, y el contrato como una franja que los une a todos.
   - Por qué: así se ve a primera vista la estructura de SOA. Consumidor y proveedor solo se comunican por mensajes y lo único que comparten es el contrato.

- **Las reglas del juego solo viven en el proveedor.**
   - Decisión: la aplicación del jugador nunca decide si un movimiento es válido. Siempre lo pide al servidor.
   - Por qué: hay un solo lugar que aplica las reglas, así que todos los jugadores ven el mismo resultado y no puede haber estados contradictorios ni trampas desde un cliente.

- **Servicios agrupados por responsabilidad del negocio.**
   - Decisión: cuatro servicios: Sistema, Partida, Jugador y Turno.
   - Por qué: cada servicio agrupa operaciones de un mismo tema del juego. Son fáciles de entender, se pueden mantener por separado y cada caso de uso se apoya en uno de ellos.

- **Un enrutador como bus de servicios.**
   - Decisión: todas las peticiones pasan por el enrutador, que las entrega al servicio según su nombre.
   - Por qué: la aplicación solo necesita conocer el nombre del servicio y la acción, no dónde está ni cómo se resuelve. Agregar un servicio no cambia la forma de pedir.

- **Catálogo de servicios.**
   - Decisión: el servicio Sistema describe qué servicios y acciones ofrece el servidor.
   - Por qué: al unirse, la aplicación comprueba que el servidor ofrece lo que necesita. Es la versión sencilla del registro de servicios de SOA.

- **Tres tipos de mensaje: petición, respuesta y evento.**
   - Decisión: además de pedir y responder, el proveedor envía eventos sin que nadie los pida.
   - Por qué: en un juego por turnos todos deben enterarse en cuanto alguien mueve. Con eventos, cada jugador actualiza su tablero de inmediato y no tiene que estar preguntando.

- **Réplica de solo lectura en el consumidor.**
   - Decisión: cada aplicación guarda una copia de la partida que se reemplaza con cada evento.
   - Por qué: las pantallas se dibujan rápido a partir de esa copia, sin pedirle todo al servidor. Al ser solo de lectura, no compite con el estado oficial.

- **El proveedor se hospeda en la computadora de un jugador.**
   - Decisión: no hay un servidor dedicado. El jugador que crea la partida (anfitrión) ejecuta también el servidor.
   - Por qué: el juego se usa en una red local entre amigos. Así no hace falta instalar ni mantener una máquina aparte. Todos tienen el mismo programa, y cualquiera puede ser anfitrión.

- **Latido y recuperación de la partida.**
   - Decisión: hay mensajes de latido periódicos y un gestor de sesión que recupera la partida.
   - Por qué: si se cae la conexión hay que detectarlo. Si el que se cae es el anfitrión, el siguiente jugador activo levanta un servidor nuevo con la última copia de la partida y los demás se reconectan.

- **Comunicación por TCP en red local con mensajes JSON.**
    - Decisión: es el único detalle técnico que aparece en el diagrama.
    - Por qué: explica qué es el canal de mensajes sin bajar al nivel de código. JSON es texto legible y fácil de revisar, y TCP asegura que los mensajes lleguen completos y en orden.

- **Nivel de abstracción del diagrama.**
    - Decisión: el diagrama usa nombres de negocio (Presentación, Proxy de servicios, Lógica del juego) en lugar de nombres de clases o paquetes.
    - Por qué: el modelo conceptual debe poder entenderse sin conocer el código. El detalle de clases, paquetes y secuencias se documenta en las vistas lógica, de desarrollo y de procesos.

## 7. Notas del diagrama

- Hay una Aplicación del Jugador por cada jugador, de 2 a 4. En el diagrama se dibuja una sola para no repetir.
- El Servidor corre en la computadora del anfitrión. Esa computadora también tiene su propia Aplicación del Jugador.
- El diagrama se elaboró en StarUML y forma parte del archivo `Proyecto_Parchis_Equipo4.mdj`, en la Vista Lógica.
