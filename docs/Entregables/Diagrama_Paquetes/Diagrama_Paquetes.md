# Vista de desarrollo: diagrama de paquetes

**Proyecto:** Parchís en red para 2 a 4 jugadores
**Equipo:** Equipo 4
**Materia:** Arquitectura de Software
**Estilo arquitectónico asignado:** Arquitectura Orientada a Servicios (SOA)

---

## 1. Propósito del documento

Este documento presenta los **paquetes del código fuente** (`src/`) del Parchís, **qué contiene cada uno** y **cómo dependen entre sí**. Se organiza por cada uno de los 9 componentes del diagrama de componentes (`Diagrama_Componentes.md`, sección 7). Al final se justifica la agrupación.

## 2. Diagramas de paquetes

Fuente: modelo StarUML `Proyecto_Parchis_Equipo4.mdj`, paquete "Paquetes". Hay doce diagramas: tres de **vista de conjunto** (2.1 a 2.3) y nueve **enfocados**, uno por cada componente del diagrama de componentes (2.4 a 2.12), que muestran solo los paquetes del componente con sus clases y, colapsados (sin clases), los paquetes de los que depende.

### 2.1 Vista general (vista de conjunto)

![Paquetes - General](img/Paquetes_General.png)

Los 11 paquetes del sistema y las 30 dependencias entre ellos (flechas «usa»). No muestra clases.

### 2.2 Servidor (vista de conjunto)

![Paquetes - Servidor](img/Paquetes_Servidor.png)

Paquetes del lado proveedor (`servidor`, `servidor.servicios`), más `modelo`, `protocolo` y `comun`, con las clases de cada uno.

### 2.3 Componentes del servidor (vista de conjunto)

![Paquetes - Servidor (TCP, enrutador, publicador y servicios)](img/Paquetes_Servidor_Componentes.png)

Vista de conjunto de los cuatro componentes del lado proveedor, que se detallan por separado en 2.7 a 2.9 y 2.11: `servidor` y `servidor.servicios` con sus clases; `modelo`, `protocolo` y `comun` colapsados. Como Servidor TCP, Enrutador y Publicador comparten el paquete `servidor`, una nota dentro del diagrama lista qué clases son de cada componente (Servidor TCP, Enrutador de servicios, Publicador de eventos y las clases de `servidor.servicios`). Se dibujan las 8 dependencias que salen de los dos paquetes, incluido el ciclo `servidor` <-> `servidor.servicios` (ver sección 3).

### 2.4 Vistas

![Paquetes - Vistas](img/Paquetes_Vistas.png)

Diagrama enfocado del componente Vistas: `vista` y `vista.swing` con sus clases e interfaces, y `vista.swing.recursos` sin clases (solo contiene `tablero.png`; una nota lo aclara). `controlador`, `cliente` y `modelo` aparecen colapsados. Se dibujan las 6 dependencias que salen de `vista` y `vista.swing`: `vista.swing` -> `vista`, `controlador`, `cliente`, `modelo` y `vista` -> `cliente`, `modelo`.

### 2.5 Controladores

![Paquetes - Controladores](img/Paquetes_Controladores.png)

Diagrama enfocado del componente Controladores: `controlador` con sus clases. Colapsados quedan `vista`, `cliente`, `modelo`, `protocolo` y `comun`. Se dibujan las 5 dependencias que salen de `controlador`: hacia `vista`, `cliente`, `modelo`, `protocolo` y `comun`.

### 2.6 Cliente remoto

![Paquetes - Cliente remoto](img/Paquetes_Cliente_remoto.png)

Diagrama enfocado del componente Cliente remoto: `cliente` con sus clases. Colapsados quedan `modelo`, `protocolo` y `comun`. Se dibujan las 3 dependencias que salen de `cliente`: hacia `modelo`, `protocolo` y `comun`. `cliente` no depende de `controlador` ni de `vista`: son ellos los que lo usan a él.

### 2.7 Servidor TCP

![Paquetes - Servidor TCP](img/Paquetes_Servidor_TCP.png)

Diagrama enfocado del componente Servidor TCP: el paquete `servidor` con solo sus clases (`ServidorTcp`, `ConexionCliente`, `ParchisServidor`, `DireccionesLocales`). Colapsados quedan `servidor.servicios`, `modelo`, `protocolo` y `comun`. Se dibujan las 4 dependencias que usan sus clases: `servidor.servicios` (`ParchisServidor` crea los servicios), `modelo` (`ConexionCliente` guarda el `Jugador` de la conexión), `protocolo` (lee y escribe `Sobre` con `Tramas`) y `comun` (`ServidorTcp` realiza `ServidorHospedado` y `ParchisServidor` realiza `Hospedaje`). Una nota aclara que el paquete `servidor` también contiene las clases del Enrutador y del Publicador.

### 2.8 Enrutador de servicios

![Paquetes - Enrutador de servicios](img/Paquetes_Enrutador_de_servicios.png)

Diagrama enfocado del componente Enrutador de servicios: el paquete `servidor` con solo sus clases (`EnrutadorServicios`, `Servicio`, `ServicioBase`, `Accion`, `ContextoPeticion`). Colapsados quedan `modelo`, `protocolo` y `comun`. Se dibujan las 3 dependencias que usan sus clases: `modelo` (`ContextoPeticion` entrega el `Jugador` que hizo la petición), `protocolo` (el enrutador recibe y responde `Sobre` con códigos del `Contrato`) y `comun` (las excepciones de negocio y validación se convierten en respuestas de error).

### 2.9 Servicios

![Paquetes - Servicios](img/Paquetes_Servicios.png)

Diagrama enfocado del componente Servicios: el paquete `servidor.servicios` completo (`ServicioSistema`, `ServicioPartida`, `ServicioJugador`, `ServicioTurno`). Colapsados quedan `servidor`, `modelo`, `protocolo` y `comun`. Se dibujan las 4 dependencias que salen del paquete: `servidor` (cada servicio hereda de `ServicioBase` y usa `ContextoPeticion` y `SnapshotPartida`), `modelo` (los servicios operan sobre la `Partida`), `protocolo` (nombres de acciones y campos del `Contrato`) y `comun` (lanzan `ValidacionException` y `ErrorNegocioException`). La dependencia hacia `servidor` forma, con la inversa, el ciclo explicado en la sección 3.

### 2.10 Modelo del juego

![Paquetes - Modelo del juego](img/Paquetes_Modelo.png)

Diagrama enfocado del componente Modelo del juego: `modelo` con sus clases y `comun` colapsado. La única dependencia es `modelo` -> `comun` (por `ErrorNegocioException`); el modelo no conoce la red ni el protocolo.

### 2.11 Publicador de eventos

![Paquetes - Publicador de eventos](img/Paquetes_Publicador_de_eventos.png)

Diagrama enfocado del componente Publicador de eventos: el paquete `servidor` con solo sus clases (`PublicadorEventos`, `ContextoServidor`, `RestauradorPartida`, `SnapshotPartida`). Colapsados quedan `modelo`, `protocolo` y `comun`. Se dibujan las 3 dependencias que usan sus clases: `modelo` (`PublicadorEventos` implementa `PartidaObserver`; `ContextoServidor` guarda la `Partida`), `protocolo` (cada cambio se difunde como un `Sobre` de tipo EVENT) y `comun` (`ContextoServidor` y `RestauradorPartida` lanzan las excepciones de negocio).

### 2.12 Protocolo

![Paquetes - Protocolo](img/Paquetes_Protocolo.png)

Diagrama enfocado del componente Protocolo, que agrupa los dos paquetes compartidos por consumidor y proveedor: `protocolo` y `comun`, con sus clases. Ninguno de los dos depende de otro paquete del sistema, por eso no hay flechas.

### Cómo leer los diagramas

- **Caja con pestaña:** un paquete Java. Dentro van sus clases, interfaces, enumeraciones y records (las clases anidadas se escriben `Externa.Interna`).
- **Flecha punteada «usa»:** el paquete de origen importa clases del paquete de destino.
- Las dependencias se verificaron contra los `import` de `src/`: las 30 flechas del diagrama general coinciden exactamente con los imports reales. Los diagramas enfocados reutilizan los mismos paquetes, clases y dependencias del modelo; solo dibujan las flechas que salen de los paquetes del componente.
- **Paquete colapsado:** caja sin clases; es un paquete del que depende el componente y que se describe en su propio diagrama.

## 3. Vista general de paquetes y dependencias

| Paquete | Lado | Componente | Depende de |
|---|---|---|---|
| `vista` | Aplicación del Jugador | Vistas | `cliente`, `modelo` |
| `vista.swing` | Aplicación del Jugador | Vistas | `vista`, `controlador`, `cliente`, `modelo` |
| `vista.swing.recursos` | Aplicación del Jugador | Vistas | (solo imagen, sin código) |
| `controlador` | Aplicación del Jugador | Controladores | `vista`, `cliente`, `modelo`, `protocolo`, `comun` |
| `cliente` | Aplicación del Jugador | Cliente remoto | `protocolo`, `modelo`, `comun` |
| `servidor` | Servidor | Servidor TCP, Enrutador, Publicador | `servidor.servicios`, `modelo`, `protocolo`, `comun` |
| `servidor.servicios` | Servidor | Servicios | `servidor`, `modelo`, `protocolo`, `comun` |
| `modelo` | Servidor | Modelo del juego | `comun` |
| `protocolo` | Compartido | Protocolo | nada |
| `comun` | Compartido | Protocolo | nada |
| `parchis` | Aplicación del Jugador | (ninguno; arranque) | `vista`, `vista.swing`, `controlador`, `cliente` |
| `main` | Arranque | (ninguno) | `parchis`, `cliente`, `servidor` |

### Dirección de las dependencias

Las dependencias van de **lo específico a lo compartido**:

1. `main` y `parchis` están arriba: solo ensamblan.
2. `vista.swing` -> `controlador` -> `cliente` (y `vista`): es la cadena MVC del consumidor. `vista.swing` depende de `controlador` porque las ventanas le avisan las acciones del usuario; `controlador` solo conoce las interfaces de `vista`, nunca `vista.swing`.
3. `servidor` y `servidor.servicios` forman el proveedor.
4. Abajo quedan `modelo`, `protocolo` y `comun`, que no dependen de nada del consumidor ni del proveedor (la única flecha es `modelo` -> `comun`, por `ErrorNegocioException`).

**Ningún paquete del consumidor importa `servidor` ni `servidor.servicios`.** La única excepción es `main`, que arranca el servidor cuando el jugador es anfitrión. Tampoco el servidor importa `cliente`, `controlador`, `vista` ni `vista.swing`. Cliente y servidor solo se comunican por `protocolo` y `comun`.

### Ciclo `servidor` <-> `servidor.servicios`

Es el único ciclo del sistema y es intencional:

- `servidor` -> `servidor.servicios`: `ParchisServidor` crea y registra los cuatro servicios.
- `servidor.servicios` -> `servidor`: cada servicio extiende `ServicioBase` y recibe un `ContextoServidor` (y `SnapshotPartida`), que están en `servidor`.

Se aceptó porque `servidor.servicios` es un subpaquete del mismo componente proveedor y los servicios deben poder enchufarse al enrutador. Si se quisiera romper el ciclo, habría que mover `Servicio`, `ServicioBase`, `Accion` y los contextos a un paquete aparte (por ejemplo `servidor.nucleo`), y que `ParchisServidor` fuera lo único que conociera ambos. Hoy no se hace para no complicar el código.

## 4. Paquetes por componente

Cada tabla lista **todas** las clases del paquete, verificadas contra `src/`. Las clases anidadas aparecen con su clase externa.

### 4.1 Vistas

**Paquetes:** `vista`, `vista.swing`, `vista.swing.recursos`.
**Diagrama enfocado:** 2.4 "Paquetes - Vistas" (incluye `vista.swing.recursos`, sin clases). **Vista de conjunto:** "Paquetes - General" (`recursos` no se dibuja).

#### `vista`: contratos de las pantallas

| Elemento | Responsabilidad |
|---|---|
| `Navegador` (interfaz) | Permite a los controladores cambiar de pantalla. |
| `VistaRegistro` (interfaz) | Lo que debe poder mostrar la pantalla de registro. |
| `VistaConfigurarPartida` (interfaz) | Lo que debe poder mostrar la pantalla de configurar partida. |
| `VistaUnirse` (interfaz) | Lo que debe poder mostrar la pantalla de unirse. |
| `VistaSalaEspera` (interfaz) | Lo que debe poder mostrar la sala de espera. |
| `VistaTableroRed` (interfaz) | Lo que debe poder mostrar la pantalla del tablero. |
| `VistaAbandonarPartida` (interfaz) | Lo que debe mostrar la pantalla al abandonar la partida. |

#### `vista.swing`: implementación con Swing

| Elemento | Responsabilidad |
|---|---|
| `VentanaInicio` | Ventana de inicio: crear partida o unirse. |
| `VentanaRegistro` | Registro: nombre, color y avatar. |
| `VentanaConfigurarPartida` | Crear partida: puerto y cantidad de jugadores. |
| `VentanaUnirse` | Unirse: dirección y puerto del servidor. |
| `VentanaSalaEspera` | Sala de espera: lista de jugadores y botones de listo e iniciar. |
| `VentanaTablero` | Juego: tablero, turno, dado, jugadores y botón de abandonar. |
| `PanelTablero` | Dibuja el tablero y las fichas y deja elegir una ficha con un clic. |
| `PanelTablero.OyenteFicha` (interfaz) | Recibe el número de la ficha a la que se dio clic. |
| `PanelTablero.Hueco` (record, privado) | Zona de pantalla donde se puede hacer clic sobre una ficha. |
| `VentanaRegistro.Circulo` (clase privada) | Círculo seleccionable para elegir color y avatar. |
| `Campo` | Campo de texto con etiqueta y mensaje de error. |
| `IconoAvatar` | Círculo del avatar con un aro del color de la ficha. |
| `CoordenadasTablero` | Calcula en qué punto de la imagen se dibuja cada casilla y ficha. |
| `Estilos` | Estilo común de las ventanas: colores, botones y mensajes emergentes. |
| `Paleta` | Color de pantalla que corresponde a cada color de jugador. |

#### `vista.swing.recursos`

| Elemento | Responsabilidad |
|---|---|
| `tablero.png` | Imagen del tablero que dibuja `PanelTablero`. No contiene clases. |

### 4.2 Controladores

**Paquete:** `controlador`. **Diagrama enfocado:** 2.5 "Paquetes - Controladores". **Vista de conjunto:** "Paquetes - General".

| Clase | Responsabilidad |
|---|---|
| `RegistroController` | Caso "Registrar jugador": muestra los colores libres y registra al jugador. |
| `ConfigurarPartidaController` | Caso "Configurar partida": valida puerto y cantidad de jugadores y crea la partida. |
| `SolicitarUnirseController` | Caso "Unirse a partida": valida dirección y puerto y se conecta. |
| `SolicitudInicioController` | Sala de espera: marca al jugador como listo y muestra quién lo está. Implementa `ReplicaPartida.Observador`. |
| `IniciarPartidaController` | Caso "Iniciar partida" (solo el anfitrión). |
| `EjercerTurnoRedController` | Caso "Ejercer turno": lanza el dado, mueve fichas y actualiza el tablero cuando la partida cambia. Implementa `ReplicaPartida.Observador`. |
| `AbandonarPartidaController` | Caso "Abandonar partida". |
| `ErroresRed` (solo visible en el paquete) | Muestra en la vista los errores del servidor: en el campo afectado o en un mensaje. |

### 4.3 Cliente remoto

**Paquete:** `cliente`. **Diagrama enfocado:** 2.6 "Paquetes - Cliente remoto". **Vista de conjunto:** "Paquetes - General".

| Elemento | Responsabilidad |
|---|---|
| `ClienteTcp` | Conexión con el servidor: envía peticiones, espera respuestas y entrega los eventos. |
| `ParchisRemoto` | Proxy del servidor: cada método pide una acción (crear, registrarse, lanzar dado, etc.). |
| `SesionCliente` | Sesión del jugador: conexión, datos y copia de la partida. Si es anfitrión, arranca el servidor mediante `Hospedaje`. |
| `ReplicaPartida` | Guarda la última copia de la partida y avisa a sus observadores. |
| `ReplicaPartida.Observador` (interfaz) | Lo implementa quien quiera enterarse de que la copia cambió. |
| `PartidaVista` (record) | Copia del estado de la partida que usan controladores y vistas. |
| `PartidaVista.JugadorVista` (record) | Datos de un jugador en la copia. |
| `PartidaVista.FichaVista` (record) | Número de una ficha y su posición. |
| `ResultadoTiro` (record) | Resultado de lanzar el dado: valor, si se perdió el turno y si hay fichas para mover. |
| `ErrorServicioException` | Error que devolvió el servidor al responder una petición. |
| `HiloUi` | Ejecuta código en el hilo de la interfaz de Swing. |

### 4.4 Servidor TCP

**Paquete:** `servidor` (comparte paquete con el Enrutador y el Publicador; se distingue por clase). Usa `comun`. **Diagrama enfocado:** 2.7 "Paquetes - Servidor TCP". **Vista de conjunto:** 2.3 (nota con las clases de cada componente), "Paquetes - Servidor" y "General".

| Elemento | Responsabilidad |
|---|---|
| `ServidorTcp` | Acepta las conexiones de los jugadores y les envía mensajes. Implementa `comun.ServidorHospedado`. |
| `ConexionCliente` | Conexión de un jugador: recibe sus peticiones y le envía respuestas y eventos. |
| `ParchisServidor` | Arma el servidor: registra los servicios y lo pone a escuchar. Implementa `comun.Hospedaje`. |
| `DireccionesLocales` (solo visible en el paquete) | Obtiene las IP del equipo para que los demás se conecten. |

### 4.5 Enrutador de servicios

**Paquete:** `servidor`. **Diagrama enfocado:** 2.8 "Paquetes - Enrutador de servicios". **Vista de conjunto:** 2.3 (nota con las clases de cada componente), "Paquetes - Servidor" y "General".

| Elemento | Responsabilidad |
|---|---|
| `EnrutadorServicios` | Manda cada petición al servicio que corresponde y arma el catálogo de servicios. |
| `Servicio` (interfaz) | Servicio con un nombre y varias acciones. |
| `ServicioBase` (abstracta) | Base de los servicios: guarda sus acciones y ejecuta la pedida. |
| `Accion` (interfaz) | Una acción de un servicio (por ejemplo `lanzarDado`). |
| `ContextoPeticion` | Quién hizo la petición: su conexión y el jugador asociado. |

### 4.6 Servicios

**Paquete:** `servidor.servicios`. **Diagrama enfocado:** 2.9 "Paquetes - Servicios". **Vista de conjunto:** 2.3 (nota con las clases de cada componente), "Paquetes - Servidor" y "General".

| Clase | Responsabilidad |
|---|---|
| `ServicioSistema` | Comprueba que la conexión sigue viva (`ping`) y describe los servicios disponibles (`describir`). |
| `ServicioPartida` | Crear la partida, unirse, iniciarla y consultar su estado. |
| `ServicioJugador` | Registrarse, marcarse como listo, abandonar y reanudar la partida. |
| `ServicioTurno` | Lanzar el dado y mover fichas. |

### 4.7 Modelo del juego

**Paquete:** `modelo`. **Diagrama enfocado:** 2.10 "Paquetes - Modelo del juego". **Vista de conjunto:** "Paquetes - Servidor" y "General" (en el General también se ve que vistas, controladores y cliente usan `modelo` para mostrar la partida, por ejemplo `Color` y los estados).

| Elemento | Responsabilidad |
|---|---|
| `Partida` | Controla jugadores, turnos, dado y movimiento; avisa a sus observadores de cada cambio. |
| `Partida.Instantanea` (record) | Datos del turno que se guardan para restaurar la partida. |
| `PartidaObserver` (interfaz) | La implementa quien quiera enterarse de los cambios de la partida. |
| `Evento` (enum) | Cambios que se avisan a los observadores (dado lanzado, ficha movida, etc.). |
| `Tablero` | Tablero de 68 casillas; sabe dónde está cada ficha y si hay barreras. |
| `Casilla` (abstracta) | Casilla del tablero; puede ser normal o segura. |
| `CasillaNormal` | Casilla donde una ficha puede ser capturada. |
| `CasillaSeguro` | Casilla segura: no se capturan fichas. |
| `CasillaSalida` | Casilla segura donde salen las fichas de un color. |
| `Ficha` | Ficha de un jugador y su posición en el recorrido. |
| `Jugador` | Nombre, color, avatar, estado y sus cuatro fichas. |
| `Dado` | Dado de seis caras. |
| `Recorrido` | Camino de una ficha de cierto color, de su salida a la meta. |
| `ReglasJuego` (interfaz) | Decide qué movimientos son válidos y qué pasa al mover. |
| `ReglasEstandar` | Reglas normales: salir con 5, barreras, capturas, bonos y meta exacta. |
| `ResultadoLanzamiento` (record) | Quién tiró, qué salió y qué fichas puede mover. |
| `ResultadoMovimiento` (record) | De dónde a dónde fue la ficha, qué capturó y si ganó bonificación. |
| `Color` (enum) | Colores de los jugadores. |
| `EstadoFicha` (enum) | En casa, en el recorrido, en el pasillo final o en la meta. |
| `EstadoJugador` (enum) | Esperando, listo o abandonó. |
| `EstadoPartida` (enum) | En espera, en juego o terminada. |
| `FaseTurno` (enum) | Esperando el dado o esperando mover una ficha. |

### 4.8 Publicador de eventos

**Paquete:** `servidor`. **Diagrama enfocado:** 2.11 "Paquetes - Publicador de eventos". **Vista de conjunto:** 2.3 (nota con las clases de cada componente), "Paquetes - Servidor" y "General".

| Elemento | Responsabilidad |
|---|---|
| `PublicadorEventos` | Implementa `modelo.PartidaObserver`; avisa a todos los jugadores conectados cada vez que la partida cambia. Usa `SnapshotPartida`. |
| `SnapshotPartida` | Convierte la partida en una copia enviable a los jugadores. |
| `ContextoServidor` | Guarda la partida del servidor, la comparte entre los servicios y le registra el `PublicadorEventos` como observador. |
| `RestauradorPartida` (solo visible en el paquete) | Recrea una partida a partir de una copia cuando cambia el anfitrión. |

### 4.9 Protocolo (compartido)

**Paquetes:** `protocolo` y `comun`. **Diagrama enfocado:** 2.12 "Paquetes - Protocolo". **Vista de conjunto:** 2.1 y 2.2.

#### `protocolo`

| Elemento | Responsabilidad |
|---|---|
| `Contrato` | Nombres que comparten cliente y servidor. Sus clases anidadas agrupan: |
| `Contrato.Servicios` | Nombres de los servicios. |
| `Contrato.Acciones` | Nombres de las acciones de cada servicio. |
| `Contrato.Campos` | Nombres de los datos de peticiones y respuestas. |
| `Contrato.Snapshot` | Nombres de los datos de la copia de la partida. |
| `Contrato.Eventos` | Avisos que manda el servidor cuando la partida cambia. |
| `Contrato.Errores` | Tipos de error que puede devolver el servidor. |
| `Sobre` | Mensaje que viaja entre cliente y servidor (petición, respuesta o evento). |
| `Sobre.Tipo` (enum) | `REQUEST`, `RESPONSE` o `EVENT`. |
| `MiniJson` | Convierte datos a texto JSON y de regreso. |
| `MiniJson.Lector` (privada) | Recorre el texto JSON y lo convierte en datos. |
| `Tramas` | Lee y escribe los mensajes en la conexión, uno por línea. |
| `Tramas.Lector` / `Tramas.Escritor` | Leen / escriben los mensajes de la conexión. |
| `ProtocoloException` | Mensaje con formato incorrecto o que pide algo inexistente. |

#### `comun`

| Elemento | Responsabilidad |
|---|---|
| `Hospedaje` (interfaz) | Permite arrancar el servidor en el equipo del anfitrión sin que el cliente conozca cómo está hecho. La implementa `ParchisServidor`. |
| `ServidorHospedado` (interfaz) | Servidor que ya corre en el equipo del anfitrión. La implementa `ServidorTcp`. |
| `ErrorNegocioException` | Se rompió una regla del juego (color ocupado, partida llena). |
| `ValidacionException` | Un dato del usuario no es válido; indica el campo. |

## 5. Paquetes que no son un componente

| Paquete | Contenido | Dónde se ubica |
|---|---|---|
| `parchis` | `AppJugador`: cambia entre las ventanas, ensambla vistas, controladores y cliente (implementa `Navegador`). | Parte de la Aplicación del Jugador (arranque). Aparece en "Aplicación del Jugador" y "General". |
| `main` | `Main`: punto de entrada; abre la aplicación del jugador. | Arranque. Importa `parchis`, `cliente` y `servidor`; es la única excepción a que el consumidor no conozca al servidor. |

## 6. Justificación de la agrupación

- **Separación por lado SOA.** El consumidor (`vista`, `vista.swing`, `controlador`, `cliente`, `parchis`) y el proveedor (`servidor`, `servidor.servicios`, `modelo`) no se importan entre sí. Lo único común está en `protocolo` y `comun`. Cada lado puede cambiar por dentro sin afectar al otro.
- **Separación por capa MVC en el cliente.** `vista` (contratos) y `vista.swing` (Swing) forman la vista; `controlador` es el controlador; `cliente` guarda la réplica de la partida (modelo local). `controlador` solo importa `vista`, así que cambiar Swing no lo afecta.
- **Interfaces en un paquete aparte de su implementación.** `vista` separado de `vista.swing`, y `comun` con `Hospedaje`/`ServidorHospedado`, evitan que el cliente conozca `servidor`.
- **Un paquete por responsabilidad.** `servidor.servicios` contiene solo los cuatro servicios del catálogo; `servidor` contiene el transporte (TCP), el bus (enrutador) y los eventos.
- **Modelo independiente.** `modelo` solo depende de `comun` (por `ErrorNegocioException`); no conoce red, protocolo ni interfaz. La única copia oficial del juego vive ahí y solo la usan los servicios; las vistas, controladores y cliente solo toman tipos de apoyo como `Color` y los estados.
- **Contrato compartido y neutro.** `protocolo` y `comun` no dependen de nada, de modo que ambos lados pueden usarlos sin crear ciclos.
- **Coherencia con el código.** La asignación clase -> paquete de estos diagramas es la misma que la de `src/`: cada clase aparece en exactamente un paquete.

## 7. Notas

- Los componentes Servidor TCP, Enrutador de servicios y Publicador de eventos comparten el paquete `servidor`; por eso las secciones 4.4, 4.5 y 4.8 se reparten sus clases.
- `vista.swing.recursos` no tiene clases Java: se dibuja vacío solo en el diagrama 2.4 y no aparece en los diagramas de conjunto.
- Los archivos `.form` de `vista/swing` son del diseñador de NetBeans y no son clases.
- El diagrama se elaboró en StarUML y forma parte de `Proyecto_Parchis_Equipo4.mdj`.
