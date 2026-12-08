# Vista de procesos: flujo principal de cada componente

**Proyecto:** Parchís en red para 2 a 4 jugadores
**Equipo:** Equipo 4
**Materia:** Arquitectura de Software
**Estilo arquitectónico asignado:** Arquitectura Orientada a Servicios (SOA)

---

## 1. Propósito del documento

Este documento presenta **un diagrama de secuencia por cada componente** del sistema. Cada diagrama muestra **el flujo principal del componente**: qué recibe, con quién colabora y qué entrega. Son nueve componentes:

| Lado | Componentes |
|---|---|
| Consumidor (aplicación del jugador) | Vistas, Controladores, Cliente remoto |
| Proveedor (servidor) | Servidor TCP, Enrutador de servicios, Servicios, Modelo del juego, Publicador de eventos |
| Compartido | Protocolo |

## 2. Notación

- **Caja:** un objeto que participa. Los nombres son clases reales del código fuente.
- **Flecha continua:** llamada a un método. **Flecha punteada:** respuesta. **Flecha al mismo objeto:** trabajo interno.
- **`«create»`:** el mensaje crea al objeto de destino.
- **`«externo»`:** participante que **no pertenece al componente** del diagrama, pero interactúa con él.
- **«Componente» sobre el nombre:** indica a qué componente pertenece cada participante, según la tabla de paquetes del documento `Diagrama_Componentes`. Por eso, por ejemplo, `Accion` y `ContextoPeticion` aparecen como «Enrutador de servicios» (son los tipos que el enrutador define y los servicios implementan) y `ContextoServidor` como «Publicador de eventos». El actor (jugador) no lleva componente.
- **Recuadros `alt`, `opt` y `loop`:** alternativas, pasos opcionales y repeticiones; la condición va entre corchetes.

Todos los diagramas salen del modelo StarUML `Proyecto_Parchis_Equipo4.mdj`, paquete "Vista de Procesos / Flujo principal de cada componente".

---

## 3. Vistas

![Flujo de Vistas](img/Diagrama_de_secuencia_Vistas.png)

**Flujo principal:** mostrar el estado del tablero y avisar cuando el jugador elige una ficha.

**Participantes:** `EjercerTurnoRedController` (controlador que usa la vista), `VentanaTablero` (ventana principal), `PanelTablero` (dibuja casillas y fichas), el jugador.

| Mensaje | Qué hace |
|---|---|
| `mostrarPartida(partida, miColor)` | El controlador entrega el estado; la ventana actualiza el panel y habilita "Lanzar dado" cuando es su turno. |
| `actualizar(partida, miColor)` / `repaint()` | El panel guarda el estado y se vuelve a dibujar. |
| `mostrarFichasMovibles(ids, pasos)` | El controlador indica qué fichas pueden moverse; se resaltan y se crean los botones "Ficha n". |
| clic sobre una ficha → `huecoEn(evento)` | El panel calcula qué ficha se tocó. |
| `fichaElegida(idFicha)` → `moverFicha(idFicha)` | La vista no decide nada: avisa al controlador. |

## 4. Controladores

![Flujo de Controladores](img/Diagrama_de_secuencia_Controladores.png)

**Flujo principal:** armar la partida en red, reaccionar a cada cambio de la réplica y cerrar la sesión al terminar.

**Participantes:** `EjercerTurnoRedController`, `VentanaTablero`, `ReplicaPartida`. `AppJugador` y `SesionCliente` aparecen como **«externo»**: `AppJugador` es quien arranca y navega entre pantallas, y `SesionCliente` es quien guarda la conexión; ninguno forma parte del componente, pero el controlador los necesita.

| Mensaje | Qué hace |
|---|---|
| `new VentanaTablero()` / `new EjercerTurnoRedController(vista, this, sesion)` | `AppJugador` crea la vista y el controlador. |
| `agregarObservador(this)` | El controlador se suscribe a los cambios de la réplica. |
| `mostrarPartida(replica.actual(), colorLocal)` | Pinta el estado inicial. |
| `setControlador(c); mostrar()` | Se conecta la vista con su controlador y se abre la ventana. |
| `alCambiar(evento, partida)` (en `loop`) | La réplica avisa de cada evento. |
| `mostrarMensaje(...)`, `mostrarPartida(...)` | El controlador traduce el evento en un mensaje y repinta. |
| `quitarObservador`, `mostrarFinPartida(texto)` (en `opt`) | Si la partida terminó, deja de observar y muestra el resultado. |
| `volverAlInicio()` → `cerrar()` → `mostrarInicio()` | Cierra la sesión y regresa a la pantalla de inicio. |

## 5. Cliente remoto

![Flujo de Cliente remoto](img/Diagrama_de_secuencia_Cliente_remoto.png)

**Flujo principal:** convertir una llamada local en una petición de red y completarla cuando llega la respuesta; además, aplicar los eventos que manda el servidor.

**Participantes:** `EjercerTurnoRedController` (cliente del componente), `ParchisRemoto`, `ClienteTcp`, `Tramas.Escritor`, `Tramas.Lector`, `ReplicaPartida`.

| Mensaje | Qué hace |
|---|---|
| `lanzarDado()` | El controlador pide la acción como un método local. |
| `solicitar("turno", "lanzarDado", {})` | `ParchisRemoto` la convierte en petición de servicio. |
| `id = idCliente + "-" + secuencia` | Se crea un identificador y una promesa con límite de 5 segundos. |
| `escribir(Sobre.peticion(...))` | Se manda por el socket desde el hilo escritor; `ClienteTcp` regresa un `CompletableFuture`. |
| `siguiente()` → trama JSON | El hilo lector espera la siguiente línea. |
| `despachar(Sobre.deJson(trama))` | Según el tipo: respuesta, evento o latido. |
| `complete(s)` / `completeExceptionally(...)` | La respuesta completa la promesa; un error de servicio la completa con excepción. |
| `ResultadoTiro.de(respuesta)` | El proxy entrega al controlador un resultado ya interpretado. |
| `aplicar(evento)` en el hilo de Swing | Los eventos actualizan la réplica sin bloquear la interfaz. |
| `solicitar("sistema", "ping", {})` | Latido periódico para mantener viva la conexión. |

## 6. Servidor TCP

![Flujo de Servidor TCP](img/Diagrama_de_secuencia_Servidor_TCP.png)

**Flujo principal:** abrir el puerto, atender a cada jugador en su propio hilo y entregar sus peticiones al enrutador.

**Participantes:** `ParchisServidor` (arranque), `ServidorTcp`, `ContextoServidor`, `ConexionCliente`, `Tramas.Lector`, `EnrutadorServicios`.

| Mensaje | Qué hace |
|---|---|
| `iniciar(puerto, enrutador)` | Abre el `ServerSocket`, lanza el hilo aceptador y los latidos cada 5 s. |
| `vincular(servidor)` | El contexto se suscribe a las desconexiones. |
| `new ConexionCliente(socket, this, enrutador)` / `run()` | Por cada jugador que se conecta se crea una conexión que corre en un hilo virtual. |
| hilo escritor (cola de 512 mensajes) | Las respuestas y eventos salen por una cola, para no depender del lector. |
| `siguiente()` → `enrutar(Sobre.deJson(trama), this)` | Se lee cada petición y se entrega al enrutador. |
| `enviar(respuesta)` | La respuesta regresa por la misma conexión. |
| `conexionCerrada(this)` → `conexionPerdida(conexion)` → `retirarJugador(jugador)` | Si el jugador se desconecta, se retira de la partida. |

## 7. Enrutador de servicios

![Flujo de Enrutador de servicios](img/Diagrama_de_secuencia_Enrutador_de_servicios.png)

**Flujo principal:** recibir una petición, elegir servicio y acción y devolver siempre un sobre de respuesta.

**Participantes:** `ConexionCliente` (quien llama), `EnrutadorServicios`, `Sobre`, `ServicioBase` (cualquiera de los servicios).

| Mensaje | Qué hace |
|---|---|
| `enrutar(req, origen)` | Entrada del componente. |
| `Sobre.error(req, SOBRE_INVALIDO \| SERVICIO_DESCONOCIDO, ...)` | Si no es un REQUEST válido o el servicio no existe. |
| `invocar(action, payload, new ContextoPeticion(origen))` | Llama al servicio con los datos y quién pregunta. |
| `Sobre.ok(req, salida)` | Camino normal: respuesta con el resultado. |
| `Sobre.error(req, NEGOCIO, ...)` | Una regla del juego no se cumplió. |
| `Sobre.error(req, VALIDACION, ...)` | Faltan datos o no son válidos. |
| `Sobre.error(req, ACCION_DESCONOCIDA \| INTERNO, ...)` | La acción no existe o hubo una falla inesperada. |
| `Sobre RESPONSE` | Se devuelve a la conexión. |

## 8. Servicios

![Flujo de Servicios](img/Diagrama_de_secuencia_Servicios.png)

**Flujo principal:** ejecutar una acción de negocio, por ejemplo `moverFicha` del servicio de turno.

**Participantes:** `EnrutadorServicios` (llamador), `ServicioTurno`, `Accion`, `ContextoPeticion`, `ContextoServidor`, `Partida`.

| Mensaje | Qué hace |
|---|---|
| `invocar("moverFicha", payload, ctx)` | Método heredado de `ServicioBase`. |
| `acciones.get("moverFicha")` | Busca la acción registrada; si no está, lanza `ACCION_DESCONOCIDA`. |
| `ejecutar(payload, ctx)` | Corre la acción. |
| `jugadorObligatorio()` | Obtiene quién hace la petición. |
| `entero(payload, "idFicha")` | Valida el dato; si falta, `ValidacionException`. |
| `partidaObligatoria()` | Obtiene la partida activa. |
| `moverFicha(jugador, idFicha)` | Llama al modelo. |
| `{desde, hasta, capturadas, llegoAMeta, bonificacion}` | Convierte el resultado en datos simples para el sobre. |

## 9. Modelo del juego

![Flujo de Modelo del juego](img/Diagrama_de_secuencia_Modelo_del_juego.png)

**Flujo principal:** validar un movimiento, aplicarlo con las reglas, decidir quién sigue y avisar a los observadores.

**Participantes:** `ServicioTurno` (llamador), `Partida`, `Jugador`, `ReglasEstandar`, `Ficha`, `Tablero`, `PartidaObserver`.

| Mensaje | Qué hace |
|---|---|
| `moverFicha(jugador, idFicha)` | Entrada. |
| `validarTurno(jugador, ESPERANDO_MOVIMIENTO)` | Revisa que sea su turno y la fase correcta. |
| `getFicha(idFicha)` | Obtiene la ficha del jugador. |
| `motivoInvalido(...)`, `resolverMovimiento(...)` | Las reglas validan y calculan el movimiento. |
| `colocarEn(hasta)`, `fichasEnCasillaComun(absoluta)` | Se mueve la ficha y se revisa la casilla. |
| `regresarABase()` (en `opt`) | Si hay ficha rival en casilla no segura, se captura. |
| `terminar(jugador, "META")` / `pasosPendientes = bonificación` / `fase = ESPERANDO_LANZAMIENTO` / `avanzarTurno()` (en `alt`) | Gana, juega la bonificación, repite tiro o pasa el turno. |
| `alCambiar(evento, this)` (en `loop`) | Avisa a cada observador. |
| `ResultadoMovimiento` | Respuesta al servicio. |

## 10. Publicador de eventos

![Flujo de Publicador de eventos](img/Diagrama_de_secuencia_Publicador_de_eventos.png)

**Flujo principal:** convertir cada cambio de la partida en un evento y mandarlo a todos los jugadores.

**Participantes:** `Partida` (origen), `PublicadorEventos`, `SnapshotPartida`, `ServidorTcp`, `ConexionCliente`.

| Mensaje | Qué hace |
|---|---|
| `alCambiar(evento, partida)` | El publicador es un `PartidaObserver`. |
| `SnapshotPartida.de(partida)` | Toma el estado completo. |
| `Sobre.evento("s-" + secuencia, "partida", evento, snapshot)` | Arma el sobre EVENT. |
| `difundir(sobre)` | Lo manda al servidor. |
| `enviar(sobre)` | Se envía a cada conexión. |
| `cerrar()` (en `alt`) | Si la cola de un cliente lento se llena, se cierra esa conexión. |
| `salida.offer(sobre)` (en `alt`) | En el caso normal, se encola y el hilo escritor lo manda. |

## 11. Protocolo

![Flujo de Protocolo](img/Diagrama_de_secuencia_Protocolo.png)

**Flujo principal:** convertir un mensaje en una trama de texto y reconstruirlo al otro lado.

**Participantes:** `ClienteTcp` y `ConexionCliente` (quienes usan el protocolo), `Sobre`, `Tramas.Escritor`, `Tramas.Lector`, `MiniJson`.

| Mensaje | Qué hace |
|---|---|
| `Sobre.peticion(messageId, "turno", "lanzarDado", payload)` | Crea el sobre REQUEST. |
| `escribir(sobre)` → `aJson()` → `MiniJson.escribir({...})` | Se serializa con los campos `v`, `type`, `messageId`, `service`, `action` y `payload`. |
| `escribe JSON + "\n" en UTF-8 y flush()` | Una trama es una línea de texto. |
| `siguiente()` | El lector toma una línea (máximo 64 KB). |
| `Sobre.deJson(trama)` → `MiniJson.leer(json)` | Se reconstruye el sobre. |
| `ProtocoloException(SOBRE_INVALIDO)` | Si la trama no es válida. |
| `Sobre (REQUEST)` | Si es válida, queda lista para enrutarse. |

---

## 12. Decisiones tomadas

1. **Un diagrama por componente**, con el flujo más representativo de cada uno. Los componentes que atienden varias acciones (Servicios, Modelo del juego) se explican con `moverFicha`, que es el flujo central del juego.
2. **Participantes reales del código.** Cada caja es una clase existente; los nombres de los mensajes son métodos reales.
3. **Participantes externos identificados.** En Controladores, `AppJugador` y `SesionCliente` se conservan pero se marcan «externo», porque no son parte del componente.
4. **Alternativas visibles.** Los errores, las capturas, el fin de partida y el cliente lento aparecen como `alt` u `opt`, para que el diagrama no muestre solo el camino feliz.
5. **Consistencia con el diagrama de comunicación.** El flujo de cada componente es una ampliación de los mensajes del documento `Diagrama_Secuencia_Comunicacion`.
