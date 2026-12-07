# Vista de desarrollo: diagrama de componentes

**Proyecto:** Parchís en red para 2 a 4 jugadores
**Equipo:** Equipo 4
**Materia:** Arquitectura de Software
**Estilo arquitectónico asignado:** Arquitectura Orientada a Servicios (SOA)

---

## 1. Propósito del documento

Este documento presenta la vista de desarrollo del Parchís. Muestra **de qué componentes de software se compone el sistema**, **qué papel juega cada uno en el estilo SOA**, **qué interfaces ofrece y requiere** y **qué paquetes del código fuente lo forman**.

Al final se explican las decisiones que se tomaron al organizar los componentes.

## 2. Diagrama de componentes

![Diagrama de componentes](img/Diagrama_de_componentes.png)

Diagrama de componentes del Parchís. Fuente: modelo StarUML `Proyecto_Parchis_Equipo4.mdj`, paquete "Vista de Desarrollo / Componentes", diagrama "Diagrama de componentes".

### Cómo leer el diagrama

- **Cajas grandes con pestaña «consumidor» y «proveedor de servicios»:** son los dos grandes bloques del sistema. La Aplicación del Jugador consume servicios; el Servidor los ofrece.
- **Cajas con dos rectángulos pequeños al lado:** son los componentes. Los que llevan «servicio» son los cuatro servicios que ofrece el proveedor.
- **Círculo (paleta):** es una interfaz que el componente **ofrece**. Se une con una línea al componente que la implementa.
- **Semicírculo:** es una interfaz que el componente **requiere**. Se une con el círculo de la interfaz que necesita.
- **Flechas punteadas «usa»:** un componente depende de otro para funcionar.
- **Componente Protocolo:** está fuera de los dos bloques porque lo comparten el consumidor y el proveedor. Es el contrato. Lo usan el Cliente remoto y todo el bloque Servidor; por eso la flecha «usa» del proveedor sale del bloque completo y no de un solo componente.
- **Nota:** muestra un ejemplo de mensaje JSON y los tres tipos de mensaje.

## 3. Resumen de componentes y su papel en SOA

| Componente | Bloque | Papel en SOA |
|---|---|---|
| **Vistas** | Aplicación del Jugador | Parte del consumidor: interfaz de usuario. |
| **Controladores** | Aplicación del Jugador | Parte del consumidor: decide qué servicio pedir. |
| **Cliente remoto** | Aplicación del Jugador | Consumidor de servicios: envía las peticiones y recibe respuestas y eventos. |
| **Servidor TCP** | Servidor | Punto de acceso del proveedor: recibe los mensajes de los consumidores. |
| **Enrutador de servicios** | Servidor | Bus de servicios: reparte cada petición al servicio correcto. |
| **Servicios** (Sistema, Partida, Jugador, Turno) | Servidor | Los servicios que ofrece el proveedor. |
| **Modelo del juego** | Servidor | Lógica de negocio que los servicios exponen. |
| **Publicador de eventos** | Servidor | Emite los eventos del proveedor hacia todos los consumidores. |
| **Protocolo** | Compartido | Contrato de servicios y formato de los mensajes. |

## 4. Descripción de cada componente

### 4.1 Aplicación del Jugador «consumidor»

Es el programa que usa cada jugador, incluido el anfitrión. Sigue el patrón MVC: Vistas, Controladores y, como parte del modelo local, la réplica de la partida que mantiene el Cliente remoto.

#### Vistas

| Aspecto | Descripción |
|---|---|
| **Descripción** | Ventanas Swing del juego: inicio, registro, configuración de la partida, unirse, sala de espera y tablero. Solo dibujan y avisan al controlador lo que hizo el usuario. No conocen la red. |
| **Papel en SOA** | Parte del **consumidor**. No invoca servicios por sí misma: lo hace a través de los controladores. |
| **Ofrece** | **Interfaces de vista**: `VistaRegistro`, `VistaConfigurarPartida`, `VistaUnirse`, `VistaSalaEspera`, `VistaTableroRed` y `VistaAbandonarPartida`, más el navegador `Navegador`. |
| **Requiere** | Nada de otros componentes del diagrama. |
| **Paquetes** | `vista` (interfaces de las vistas y `Navegador`), `vista.swing` (ventanas y paneles Swing), `vista.swing.recursos` (imágenes). |

#### Controladores

| Aspecto | Descripción |
|---|---|
| **Descripción** | Un controlador por caso de uso: registrarse, configurar la partida, solicitar unirse, solicitar el inicio, ejercer el turno y abandonar la partida. Reciben las acciones de la vista, piden la operación remota y actualizan la vista cuando cambia la réplica de la partida. |
| **Papel en SOA** | Parte del **consumidor**. Orquesta qué servicio y qué acción se piden y traduce los errores del contrato a mensajes para el jugador. |
| **Ofrece** | **Observador de la réplica** (`ReplicaPartida.Observador`), implementado por `EjercerTurnoRedController` y `SolicitudInicioController`. |
| **Requiere** | **Interfaces de vista** (de las Vistas) y **Operaciones remotas** (del Cliente remoto). |
| **Paquetes** | `controlador`. |

#### Cliente remoto

| Aspecto | Descripción |
|---|---|
| **Descripción** | Maneja la sesión del jugador, el proxy de los servicios y la réplica local de la partida. Abre la conexión TCP, envía peticiones y espera su respuesta, recibe los eventos y mantiene al día la copia de la partida. Antes de jugar consulta el catálogo del proveedor y verifica que ofrezca los servicios y acciones que necesita. Si el anfitrión se cae, puede levantar un servidor nuevo. |
| **Papel en SOA** | **Consumidor de servicios** y proxy del proveedor. Consulta el catálogo `sistema.describir` y consume los servicios Partida, Jugador y Turno. |
| **Ofrece** | **Operaciones remotas** (crear, unirse, iniciar, registrar, listo, abandonar, reanudar, lanzar dado, mover ficha). Se implementan con `SesionCliente` y `ParchisRemoto`. |
| **Requiere** | **Socket TCP** y **Hospedaje** (del Servidor TCP), **Observador de la réplica** (de los Controladores) y el componente **Protocolo**. |
| **Paquetes** | `cliente` (`ClienteTcp`, `ParchisRemoto`, `SesionCliente`, `ReplicaPartida`, `PartidaVista`, `ResultadoTiro`, `HiloUi`, `ErrorServicioException`). |

### 4.2 Servidor «proveedor de servicios»

Es el programa que corre en la computadora del anfitrión. Guarda la partida oficial, aplica las reglas y avisa a todos los jugadores.

#### Servidor TCP

| Aspecto | Descripción |
|---|---|
| **Descripción** | Escucha en el puerto que eligió el anfitrión, acepta las conexiones de los jugadores, lee un mensaje JSON por línea de cada conexión y lo entrega al enrutador. También envía las respuestas, difunde los eventos a todos y manda un latido periódico. Incluye el arranque del servidor en el equipo del anfitrión. |
| **Papel en SOA** | **Punto de acceso del proveedor**: es el extremo del lado del servidor del canal entre consumidor y proveedor. |
| **Ofrece** | **Socket TCP** (la conexión por la que llegan los mensajes) y **Hospedaje** (arrancar el servidor en el equipo del anfitrión, nuevo o restaurando una partida). |
| **Requiere** | El **Enrutador de servicios** (le pasa cada petición) y el **Protocolo**. |
| **Paquetes** | `servidor` (`ServidorTcp`, `ConexionCliente`, `ParchisServidor`, `DireccionesLocales`). Usa `comun` (`Hospedaje`, `ServidorHospedado`). |

#### Enrutador de servicios

| Aspecto | Descripción |
|---|---|
| **Descripción** | Recibe cada petición, revisa que sea válida y la entrega al servicio y a la acción que indica el mensaje. Convierte los errores en respuestas con código de error. |
| **Papel en SOA** | **Bus de servicios**: desacopla a los consumidores de la implementación de cada servicio. Es la pieza que hace posible el catálogo de servicios. |
| **Ofrece** | Nada hacia afuera del servidor; lo invoca el Servidor TCP. |
| **Requiere** | La interfaz **Servicio** (de los Servicios) y el **Protocolo**. |
| **Paquetes** | `servidor` (`EnrutadorServicios`, `Servicio`, `ServicioBase`, `Accion`, `ContextoPeticion`). |

#### Servicios (Sistema, Partida, Jugador, Turno)

| Servicio | Descripción | Acciones |
|---|---|---|
| **Sistema** | Servicio de utilería del proveedor. Su acción `describir` entrega el **catálogo** con todos los servicios y sus acciones. | `ping`, `describir` |
| **Partida** | Crea la partida, admite jugadores, la inicia y entrega su estado. | `crear`, `unirse`, `iniciar`, `estado` |
| **Jugador** | Registra al jugador, marca que está listo, lo retira de la partida y lo reincorpora tras una reconexión. | `registrar`, `listo`, `abandonar`, `reanudar` |
| **Turno** | Lanzar el dado y mover una ficha durante el turno. | `lanzarDado`, `moverFicha` |

| Aspecto | Descripción |
|---|---|
| **Papel en SOA** | Son los **servicios** del proveedor. Cada uno tiene un nombre y un conjunto de acciones, y se publica en el catálogo. |
| **Ofrece** | La interfaz **Servicio** (`nombre`, `acciones`, `invocar`). |
| **Requiere** | El **Modelo del juego** (dependencia «usa») y el **Protocolo** (nombres de servicios, acciones y campos). |
| **Paquetes** | `servidor.servicios` (`ServicioSistema`, `ServicioPartida`, `ServicioJugador`, `ServicioTurno`). |

#### Modelo del juego

| Aspecto | Descripción |
|---|---|
| **Descripción** | La partida, el tablero, las casillas, las fichas, el dado y las reglas del Parchís. Es la única copia oficial del estado del juego. Avisa de cada cambio a sus observadores. |
| **Papel en SOA** | **Lógica de negocio** que los servicios exponen. Los consumidores nunca la tocan directamente. |
| **Ofrece** | Las operaciones de la partida a los servicios. |
| **Requiere** | **Observador de la partida** (`PartidaObserver`), que implementa quien quiera enterarse de los cambios. |
| **Paquetes** | `modelo` (`Partida`, `Tablero`, `Casilla`, `CasillaNormal`, `CasillaSalida`, `CasillaSeguro`, `Ficha`, `Jugador`, `Dado`, `Recorrido`, `ReglasJuego`, `ReglasEstandar`, `PartidaObserver`, `Evento` y los tipos de estado y resultado). |

#### Publicador de eventos

| Aspecto | Descripción |
|---|---|
| **Descripción** | Escucha los cambios de la partida y, por cada uno, arma un mensaje de tipo EVENT con la copia actualizada de la partida y lo manda a todos los jugadores conectados mediante el Servidor TCP. También guarda la partida que comparten los servicios (y se registra como su observador) y la restaura a partir de esa copia cuando cambia el anfitrión. |
| **Papel en SOA** | **Emisor de eventos** del proveedor: es lo que permite que los consumidores se enteren sin preguntar. |
| **Ofrece** | **Observador de la partida** (`PartidaObserver`). |
| **Requiere** | El **Servidor TCP**, a través de «difundir eventos». |
| **Paquetes** | `servidor` (`PublicadorEventos`, `SnapshotPartida`, `ContextoServidor`, `RestauradorPartida`). |

### 4.3 Componente compartido

#### Protocolo

| Aspecto | Descripción |
|---|---|
| **Descripción** | El contrato de servicios y el formato de los mensajes. Define los nombres de los servicios, acciones, campos, eventos y códigos de error, y sabe leer y escribir los mensajes JSON de una línea. |
| **Papel en SOA** | **Contrato de servicios** y **formato de mensajes**: es el acuerdo entre consumidor y proveedor. Si ambos lo respetan, pueden cambiar por dentro sin afectarse. |
| **Ofrece** | `Contrato`, `Sobre`, `Tramas`, `MiniJson`. |
| **Requiere** | Nada. |
| **Paquetes** | `protocolo` (`Contrato`, `Sobre`, `Tramas`, `MiniJson`, `ProtocoloException`) y el paquete compartido `comun` (`Hospedaje`, `ServidorHospedado`, `ErrorNegocioException`, `ValidacionException`). |
| **Lo usan** | El Cliente remoto y todos los componentes del Servidor (Servidor TCP, Enrutador, Servicios y Publicador de eventos). |

## 5. Interfaces del diagrama

| Interfaz | La ofrece | La requiere | Qué representa |
|---|---|---|---|
| **Interfaces de vista** | Vistas | Controladores | Lo que el controlador puede pedirle a una pantalla (mostrar datos, habilitar botones, avisar errores). En el código son las interfaces `VistaXxx`. |
| **Operaciones remotas** | Cliente remoto | Controladores | Las acciones que el jugador puede pedir al proveedor sin conocer la red. |
| **Observador de la réplica** | Controladores | Cliente remoto | Aviso a los controladores de que la copia local de la partida cambió. En el código es `ReplicaPartida.Observador`. |
| **Socket TCP** | Servidor TCP | Cliente remoto | La conexión TCP por donde viajan los mensajes. |
| **Hospedaje** | Servidor TCP | Cliente remoto | Permite al cliente arrancar el servidor en su computadora sin conocer cómo está hecho. En el código es `comun.Hospedaje`, que implementa `ParchisServidor`. |
| **Servicio** | Servicios | Enrutador de servicios | Lo que el enrutador necesita de cada servicio. En el código es `servidor.Servicio`. |
| **Observador de la partida** | Publicador de eventos | Modelo del juego | Aviso de cada cambio de la partida. En el código es `modelo.PartidaObserver`. |

## 6. Contrato de mensajes (componente Protocolo)

Todos los mensajes son un objeto JSON en una línea, con el mismo **sobre**.

| Campo del sobre | Contenido |
|---|---|
| `v` | Versión del contrato (hoy `1`). |
| `type` | `REQUEST`, `RESPONSE` o `EVENT`. |
| `messageId` | Identificador que permite relacionar una respuesta con su petición. |
| `service` | Servicio al que va la petición o que origina el evento. |
| `action` | Acción solicitada (en los eventos se usa para el nombre del evento). |
| `status` | Solo en respuestas: `OK` o `ERROR`. |
| `payload` | Datos del mensaje. |
| `error` | Solo en respuestas con error: `code`, `title`, `message` y `field`. |

| Elemento del contrato | Valores |
|---|---|
| **Servicios** | `sistema`, `partida`, `jugador`, `turno`. |
| **Acciones** | `ping`, `describir` (sistema); `crear`, `unirse`, `iniciar`, `estado` (partida); `registrar`, `listo`, `abandonar`, `reanudar` (jugador); `lanzarDado`, `moverFicha` (turno). |
| **Eventos** | `JUGADOR_REGISTRADO`, `ESTADO_JUGADOR_CAMBIADO`, `PARTIDA_INICIADA`, `DADO_LANZADO`, `FICHA_MOVIDA`, `FICHA_CAPTURADA`, `FICHA_EN_META`, `TURNO_PERDIDO`, `TURNO_CAMBIADO`, `PARTIDA_TERMINADA`, `JUGADOR_ABANDONO`, `LATIDO`. |
| **Códigos de error** | `NEGOCIO`, `VALIDACION`, `INTERNO`, `JSON_INVALIDO`, `SOBRE_INVALIDO`, `SERVICIO_DESCONOCIDO`, `ACCION_DESCONOCIDA`. |

## 7. Lista de paquetes por componente

| Componente | Paquetes |
|---|---|
| Vistas | `vista`, `vista.swing`, `vista.swing.recursos` |
| Controladores | `controlador` |
| Cliente remoto | `cliente` |
| Servidor TCP | `servidor` (clases `ServidorTcp`, `ConexionCliente`, `ParchisServidor`, `DireccionesLocales`) |
| Enrutador de servicios | `servidor` (clases `EnrutadorServicios`, `Servicio`, `ServicioBase`, `Accion`, `ContextoPeticion`) |
| Servicios | `servidor.servicios` |
| Modelo del juego | `modelo` |
| Publicador de eventos | `servidor` (clases `PublicadorEventos`, `SnapshotPartida`, `ContextoServidor`, `RestauradorPartida`) |
| Protocolo (compartido) | `protocolo`, `comun` |

Paquetes del código que **no son un componente del diagrama**:

| Paquete | Contenido | Dónde se ubica |
|---|---|---|
| `main` | `Main`: punto de entrada que arranca la aplicación. | Arranque del programa. |
| `parchis` | `AppJugador`: ensambla vistas, controladores y cliente, y maneja la navegación entre pantallas. | Se considera parte de la Aplicación del Jugador (arranque). |

El paquete `comun` se agrupa con el Protocolo porque, igual que él, lo comparten el consumidor y el proveedor: tiene las excepciones de negocio y validación que viajan como códigos de error y la interfaz `Hospedaje`, que el Servidor TCP ofrece y el Cliente remoto usa.

## 8. Decisiones tomadas y su justificación

- **El contrato se separa en un componente compartido.**
   - Decisión: el Protocolo no pertenece ni al consumidor ni al proveedor.
   - Por qué: es lo único que ambos deben conocer. Lo demás puede cambiar por dentro sin afectar al otro lado.

- **El enrutador es el único camino hacia los servicios.**
   - Decisión: el Servidor TCP no llama a los servicios directamente; todo pasa por el Enrutador de servicios.
   - Por qué: se pueden agregar o cambiar servicios sin tocar la comunicación, y el catálogo siempre refleja lo que realmente se ofrece.

- **Los servicios usan el modelo, el cliente no.**
   - Decisión: solo los servicios invocan al Modelo del juego; el cliente trabaja con una réplica de la partida que se actualiza con los eventos.
   - Por qué: existe una sola copia oficial de la partida y las reglas se aplican en un solo lugar.

- **Los eventos salen por un componente propio.**
   - Decisión: el Publicador de eventos observa al modelo y entrega los mensajes al Servidor TCP.
   - Por qué: el modelo no sabe nada de la red. Un cambio en la partida se avisa a todos igual, sin importar quién lo provocó.

- **El cliente verifica el catálogo.**
   - Decisión: antes de jugar, el Cliente remoto consulta `sistema.describir` y comprueba que existan los servicios y acciones que necesita.
   - Por qué: evita jugar contra un proveedor de otra versión o incompleto.

- **La interfaz Hospedaje evita que el cliente conozca al servidor.**
   - Decisión: el cliente arranca el servidor mediante `Hospedaje`, que `ParchisServidor` implementa.
   - Por qué: cualquier jugador puede convertirse en anfitrión sin que el código del cliente dependa de las clases del servidor.

- **Interfaces entre vistas y controladores.**
   - Decisión: los controladores solo conocen las interfaces `VistaXxx`, no las ventanas Swing.
   - Por qué: se puede cambiar o probar la interfaz gráfica sin tocar los controladores.

## 9. Notas del diagrama

- Los componentes Servidor TCP, Enrutador de servicios y Publicador de eventos se implementan en el mismo paquete `servidor`; en el código se distinguen por clase, no por paquete. Por eso la sección 7 lista las clases.
- El Modelo del juego se usa del lado del servidor, pero algunas clases del paquete `modelo` (por ejemplo `Color` y los estados) también las usan las vistas, los controladores y el cliente para mostrar la partida. El diagrama dibuja solo la dependencia principal, Servicios hacia Modelo.
- Los controladores en el código trabajan con `SesionCliente`, que agrupa las operaciones remotas; `ParchisRemoto` es el proxy que las convierte en mensajes. Ambas clases forman la interfaz «Operaciones remotas».
- El Servidor TCP emite el evento `LATIDO` cada 5 segundos, bajo el servicio `sistema`, para detectar conexiones caídas.
- El diagrama se elaboró en StarUML y forma parte del archivo `Proyecto_Parchis_Equipo4.mdj`, en la Vista de Desarrollo.
