# Vista de procesos: comunicación entre jugadores

**Proyecto:** Parchís en red para 2 a 4 jugadores
**Equipo:** Equipo 4
**Materia:** Arquitectura de Software
**Estilo arquitectónico asignado:** Arquitectura Orientada a Servicios (SOA)

---

## 1. Propósito del documento

Este documento muestra, con diagramas de secuencia, **cómo se comunican los componentes del sistema para llevar un dato desde un jugador hasta los demás jugadores**. El dato elegido es el caso más importante del juego: **el jugador A mueve la ficha 2** y los demás jugadores ven el tablero actualizado.

El recorrido completo pasa por los nueve componentes del sistema:

**Vistas → Controladores → Cliente remoto → Protocolo → Servidor TCP → Enrutador de servicios → Servicios → Modelo del juego → Publicador de eventos → Servidor TCP → Protocolo → Cliente remoto → Controladores → Vistas.**

## 2. Notación

- **Cada caja del diagrama es un objeto** (un participante). Arriba de su nombre aparece, entre comillas angulares, **el componente al que pertenece**, por ejemplo «Vistas» o «Servidor TCP».
- **Flecha continua con punta rellena:** llamada a un método.
- **Flecha continua con punta abierta:** mensaje asíncrono. Aquí son las **tramas que viajan por la red TCP**.
- **Flecha punteada:** respuesta o valor devuelto.
- **Flecha que regresa al mismo objeto:** trabajo interno del participante.
- **Recuadro `loop`:** se repite una vez por cada jugador conectado.
- **Prefijos `A:` y `B:`:** indican en la aplicación de **qué jugador** vive el objeto. Los participantes sin prefijo (`: Partida`, `: ServidorTcp`…) existen una sola vez, en el servidor.
- **`conexionA` y `conexionB`** son objetos `ConexionCliente` **del lado del servidor**: el servidor tiene una conexión por cada jugador. No son la conexión del cliente.

Para que cada imagen se pueda leer, el recorrido se partió en **dos diagramas** que se enlazan en el mensaje donde la `Partida` avisa al `PublicadorEventos`.

## 3. Participantes y su papel en SOA

| Participante | Componente | Papel en SOA |
|---|---|---|
| Jugador A / Jugador B | (actor externo) | Persona que usa la aplicación |
| `VentanaTablero` | Vistas | Consumidor: muestra el tablero y recibe el clic |
| `EjercerTurnoRedController` | Controladores | Consumidor: traduce la acción del jugador en una petición de servicio |
| `ParchisRemoto` | Cliente remoto | Consumidor: *proxy* que expone los servicios remotos como métodos |
| `ClienteTcp` | Cliente remoto | Consumidor: manda peticiones, espera respuestas y recibe eventos |
| `ReplicaPartida` | Cliente remoto | Consumidor: copia local del estado de la partida, se actualiza con los eventos |
| `Sobre` / `Tramas` | Protocolo | Contrato compartido: formato del mensaje (JSON) y de la trama |
| `ConexionCliente` (`conexionA`, `conexionB`) | Servidor TCP | Proveedor: atiende a un jugador, lee peticiones y escribe respuestas y eventos |
| `ServidorTcp` | Servidor TCP | Proveedor: acepta conexiones y difunde eventos a todas |
| `EnrutadorServicios` | Enrutador de servicios | Proveedor: elige el servicio y la acción según el sobre |
| `ServicioTurno` | Servicios | Proveedor: servicio de turnos (`lanzarDado`, `moverFicha`) |
| `Partida` | Modelo del juego | Proveedor: reglas y estado del juego; avisa de cada cambio |
| `PublicadorEventos` | Publicador de eventos | Proveedor: convierte cada cambio en un evento y lo difunde |

## 4. Diagrama 1: el jugador A envía su petición

![Envío de la petición](img/Diagrama_de_secuencia_Comunicacion_entre_jugadores_1_Solicitud.png)

Fuente: modelo StarUML `Proyecto_Parchis_Equipo4.mdj`, paquete "Vista de Procesos / Comunicación entre jugadores", diagrama "Envío de un dato de un jugador a los demás - 1 Solicitud".

### Recorrido paso a paso

| # | Mensaje | Qué ocurre |
|---|---|---|
| 1 | Jugador A → `VentanaTablero`: elige la ficha 2 | El jugador hace clic sobre una ficha movible. |
| 2 | `VentanaTablero` → `EjercerTurnoRedController`: `moverFicha(2)` | La vista avisa al controlador; no conoce la red. |
| 3 | Controlador → `ParchisRemoto`: `moverFicha(2)` | El controlador pide la acción como si fuera un método local. |
| 4 | `ParchisRemoto` → `ClienteTcp`: `solicitar("turno", "moverFicha", {idFicha: 2})` | El *proxy* convierte la llamada en una petición al servicio `turno`, acción `moverFicha`. |
| 5 | `ClienteTcp` → Protocolo: `Sobre.peticion(...)` | Se crea el sobre REQUEST con un `messageId` único. |
| 6 | `ClienteTcp` → Protocolo: `Tramas.Escritor.escribir(sobre)` | El sobre se serializa a JSON y se escribe como una línea. |
| 7 | Protocolo → `conexionA`: trama REQUEST (TCP) | La trama viaja por la red hasta el servidor. |
| 8 | `conexionA` → Protocolo: `Tramas.Lector.siguiente(); Sobre.deJson(trama)` | El servidor lee la línea y reconstruye el sobre. |
| 9 | Protocolo → `conexionA`: `Sobre (REQUEST)` | Devuelve el sobre ya validado. |
| 10 | `conexionA` → `EnrutadorServicios`: `enrutar(req, conexionA)` | La conexión entrega la petición al enrutador. |
| 11 | Enrutador → `ServicioTurno`: `invocar("moverFicha", payload, ctx)` | El enrutador elige el servicio por su nombre y la acción por su nombre. |
| 12 | `ServicioTurno` → `Partida`: `moverFicha(jugadorA, 2)` | El servicio valida los datos y llama al modelo. |
| 13 | `Partida` → `PublicadorEventos`: `alCambiar(FICHA_MOVIDA, partida)` | La partida avisa que cambió. **Aquí continúa el diagrama 2.** |
| 14 | `Partida` → `ServicioTurno`: `ResultadoMovimiento` | El modelo devuelve desde, hasta, capturas, meta y bonificación. |
| 15 | `ServicioTurno` → Enrutador: `{desde, hasta, capturadas, llegoAMeta, bonificacion}` | El servicio regresa su resultado como datos simples. |
| 16–17 | Enrutador → Protocolo: `Sobre.ok(req, salida)` → `Sobre (RESPONSE)` | Se arma el sobre de respuesta con el mismo `messageId`. |
| 18 | Enrutador → `conexionA`: `respuesta` | La respuesta vuelve a la conexión de A. |
| 19 | `conexionA` → `ClienteTcp`: trama RESPONSE (TCP) | La trama viaja de regreso al jugador A. |
| 20 | `ClienteTcp`: `pendientes.get("k3x-7").complete(respuesta)` | Se completa la espera de la petición con ese `messageId`. |

## 5. Diagrama 2: el servidor avisa a los demás jugadores

![Difusión del evento](img/Diagrama_de_secuencia_Comunicacion_entre_jugadores_2_Difusion.png)

Fuente: mismo modelo, diagrama "Envío de un dato de un jugador a los demás - 2 Difusión".

### Recorrido paso a paso

| # | Mensaje | Qué ocurre |
|---|---|---|
| 1 | `Partida` → `PublicadorEventos`: `alCambiar(FICHA_MOVIDA, partida)` | Es el mensaje 13 del diagrama 1. `PublicadorEventos` está registrado como observador de la partida. |
| 2 | `PublicadorEventos`: `SnapshotPartida.de(partida)` | Toma una fotografía del estado: turno, jugadores y fichas. |
| 3–4 | Publicador → Protocolo: `Sobre.evento(...)` → `Sobre (EVENT)` | Arma un sobre de tipo EVENT con servicio `partida` y acción `FICHA_MOVIDA`. |
| 5 | Publicador → `ServidorTcp`: `difundir(evento)` | Pide al servidor que lo mande a todos los jugadores. |
| `loop` | por cada `ConexionCliente` conectada | Los pasos 6 a 13 se repiten para cada jugador. El diagrama muestra a B (el servidor también envía el evento a la conexión de A). |
| 6 | `ServidorTcp` → `conexionB`: `enviar(evento)` | El evento entra en la cola de salida de esa conexión, así un cliente lento no detiene a los demás. |
| 7 | `conexionB` → Protocolo: `Tramas.Escritor.escribir(evento)` | Se escribe la trama JSON. |
| 8 | Protocolo → `B: ClienteTcp`: trama EVENT (TCP) | La trama viaja hasta la aplicación del jugador B. |
| 9 | `B: ClienteTcp`: `despachar(EVENT)` en el hilo de Swing | Los eventos se atienden en el hilo de la interfaz para no bloquearla. |
| 10 | `ClienteTcp` → `ReplicaPartida`: `aplicar(evento)` | Actualiza la copia local del estado. |
| 11 | `ReplicaPartida` → Controlador: `alCambiar("FICHA_MOVIDA", partidaVista)` | La réplica avisa a sus observadores. |
| 12 | Controlador → `VentanaTablero`: `mostrarPartida(partida, miColor)` | El controlador manda a repintar. |
| 13 | `VentanaTablero` → Jugador B: ve el tablero actualizado | El jugador B ve la ficha en su nueva casilla. |

## 6. Decisiones tomadas

1. **Dos diagramas en lugar de uno.** El recorrido completo tiene 17 participantes y la imagen salía demasiado ancha para leerse en el PDF. Se partió en el punto donde termina la petición y empieza la difusión.
2. **Participantes por clase, agrupados por componente.** Cada caja muestra la clase real del código y el estereotipo de su componente. Así el diagrama sirve para el código y para la arquitectura.
3. **El Protocolo aparece como participante.** Es un componente compartido por cliente y servidor, por eso interviene al escribir y al leer cada trama.
4. **La petición y la difusión son mensajes distintos.** La respuesta (RESPONSE) solo regresa a quien pidió; el evento (EVENT) llega a todos. Por eso A recibe además el evento, como cualquier otro jugador.
5. **Los nombres de mensajes coinciden con el código** (`moverFicha`, `solicitar`, `enrutar`, `invocar`, `alCambiar`, `difundir`, `enviar`, `aplicar`, `mostrarPartida`).
