# Vista lógica: diagramas de clases por componente

**Proyecto:** Parchís en red para 2 a 4 jugadores
**Equipo:** Equipo 4
**Materia:** Arquitectura de Software
**Estilo arquitectónico asignado:** Arquitectura Orientada a Servicios (SOA)

---

## 1. Propósito del documento

Este documento presenta el **diagrama de clases de cada componente/subsistema** del Parchís, con las clases clave de cada uno, y explica los **patrones de diseño** (MVC, GoF y de integración) y los **principios SOLID y GRASP** que se ven en esos diagramas. Hay un diagrama por cada componente del diagrama de componentes (`../Diagrama_Componentes/Diagrama_Componentes.md`), más el diagrama de dominio como referencia conceptual.

Fuente: modelo StarUML `../StarUML/Proyecto_Parchis_Equipo4.mdj`, paquete `Vista Lógica / Modelo de Diseño / Diagramas de clases por componente`. Los diagramas se obtuvieron del código fuente (`src/`): atributos, métodos y parámetros reales. Las 84 clases `.java` aparecen en al menos un diagrama.

## 2. Notación

- Visibilidad: `+` pública, `-` privada, `#` protegida, `~` de paquete. Los miembros subrayados son estáticos; los nombres en cursiva, abstractos.
- Las clases con la etiqueta *(from paquete)* pertenecen a otro componente y se muestran sin miembros, solo para indicar con quién se relaciona el componente.
- Línea continua con punta abierta: asociación navegable (atributo), con nombre de rol y multiplicidad. Línea punteada con flecha: dependencia (la clase usa a la otra como parámetro o resultado). Triángulo hueco con línea continua: herencia. Triángulo hueco con línea punteada: realización de una interfaz.
- En las ventanas Swing se omiten los atributos que son componentes gráficos generados por NetBeans (botones, etiquetas, paneles) y la superclase externa `JFrame`.

## 3. Diagramas de clases

### Resumen: componente y diagrama

| Componente | Diagrama | Paquetes |
|---|---|---|
| Modelo del juego | [3.2](#32-modelo-del-juego) | `modelo` |
| Servicios (Sistema, Partida, Jugador, Turno) | [3.3](#33-servicios) | `servidor.servicios`, `servidor` |
| Servidor TCP | [3.4](#34-servidor-tcp) | `servidor` |
| Enrutador de servicios | [3.5](#35-enrutador-de-servicios) | `servidor` |
| Publicador de eventos | [3.6](#36-publicador-de-eventos) | `servidor` |
| Protocolo | [3.7](#37-protocolo) | `protocolo`, `comun` (clases en 3.12) |
| Cliente remoto | [3.8](#38-cliente-remoto) | `cliente` |
| Controladores | [3.9](#39-controladores) | `controlador` |
| Vistas | [3.10](#310-vistas) | `vista`, `vista.swing` |
| *(complementario)* MVC del cliente (CU6 y CU7) | [3.11](#311-mvc-del-cliente-ejercer-turno-y-abandonar-partida) | `vista`, `controlador`, `cliente`, `parchis` |
| *(complementario)* Arranque y paquete común | [3.12](#312-arranque-y-paquete-común) | `main`, `parchis`, `comun` |
| *(complementario)* Dominio, conceptual | [3.1](#31-diagrama-de-dominio) | — |

Los nueve componentes del diagrama de componentes tienen cada uno su diagrama de clases (3.2 a 3.10). Los diagramas complementarios muestran el patrón MVC completo, el arranque y el modelo conceptual.

### 3.1 Diagrama de dominio

![Clases - Dominio](img/Diagrama_de_clases_Dominio.png)

*Figura 1. Diagrama de clases de entidades (dominio)*

Modelo conceptual con `Partida`, `Jugador`, `Ficha`, `Tablero`, `Dado` y las enumeraciones `EstadoPartida`, `EstadoJugador`, `EstadoFicha` (`EN_BASE`, `EN_RECORRIDO`, `EN_PASILLO`, `EN_META`) y `Color`. Sus nombres están alineados con el código: `Partida` ofrece `solicitarAcceso`, `coloresOcupados`, `agregarJugador`, `todosListos`, `cambiarListo` e `iniciar` (que también elige al jugador inicial) y se compone de su `Tablero` y su `Dado`; tiene de 0 a 4 jugadores, porque la partida en espera empieza vacía y se necesitan al menos 2 para iniciar; el anfitrión es la asociación `Partida.anfitrion` hacia `Jugador` (0..1, porque no existe hasta que se registra el primer jugador); `Tablero.TOTAL_CASILLAS` es la constante de 68 casillas comunes; `Jugador.fichasEnMeta()` y `Ficha.getEstado()` son operaciones calculadas.

### 3.2 Modelo del juego

![Clases - Modelo del juego](img/Diagrama_de_clases_Modelo_del_juego.png)

*Figura 2. Clases del modelo del juego*

Lógica de negocio. Es la única copia oficial del estado de la partida; no conoce la red ni el protocolo (solo depende de `comun`).

| Clase | Responsabilidad |
|---|---|
| `Partida` | Agregado raíz. Lleva el estado, el turno, los jugadores y la fase; expone `agregarJugador`, `cambiarListo`, `iniciar`, `lanzarDado`, `moverFicha`, `retirarJugador` y `restaurar`. Avisa los cambios a sus `PartidaObserver`. Compone `Tablero` y `Dado` y aplica las reglas por medio de `ReglasJuego`. |
| `PartidaObserver` (interfaz) | `alCambiar(Evento, Partida)`: observador de los cambios de la partida. |
| `ReglasJuego` (interfaz) / `ReglasEstandar` | Reglas del Parchís: `motivoInvalido`, `fichasMovibles`, `resolverMovimiento`, `maxSeisConsecutivos`. |
| `Tablero`, `Recorrido` | Casillas comunes, recorrido por color, conversión a posición absoluta, barreras y fichas por casilla. |
| `Casilla` (abstracta), `CasillaNormal`, `CasillaSeguro`, `CasillaSalida` | Jerarquía de casillas; `CasillaSalida` especializa a `CasillaSeguro`. |
| `Jugador`, `Ficha`, `Dado` | Entidades. `Jugador` compone sus 4 `Ficha`. |
| `ResultadoLanzamiento`, `ResultadoMovimiento`, `Partida.Instantanea` | Resultado de cada operación y copia del estado para restaurarlo. |
| `Color`, `EstadoPartida`, `EstadoJugador`, `EstadoFicha`, `FaseTurno`, `Evento` | Enumeraciones. |

### 3.3 Servicios

![Clases - Servicios](img/Diagrama_de_clases_Servicios.png)

*Figura 3. Clases de los servicios*

| Clase | Responsabilidad |
|---|---|
| `Servicio` (interfaz) | Contrato de un servicio: `nombre()`, `acciones()`, `invocar(accion, payload, ctx)`. |
| `Accion` (interfaz) | `ejecutar(payload, ContextoPeticion)`; cada acción de un servicio es una `Accion` registrada como lambda. |
| `ServicioBase` (abstracta) | Realiza `Servicio`. Guarda el mapa de acciones, ofrece `registrar` (protegido), implementa `invocar` (final) y los lectores `texto` y `entero`. |
| `ServicioSistema` (`ping`, `describir`), `ServicioPartida` (`crear`, `unirse`, `iniciar`, `estado`), `ServicioJugador` (`registrar`, `listo`, `abandonar`, `reanudar`), `ServicioTurno` (`lanzarDado`, `moverFicha`) | Heredan de `ServicioBase` y registran sus acciones en el constructor. Usan `ContextoServidor` (y por él a `Partida`); `ServicioPartida`, `ServicioJugador` y `ServicioTurno` responden con `SnapshotPartida` y lanzan `ValidacionException`/`ErrorNegocioException`; `ServicioSistema` usa `EnrutadorServicios` para armar el catálogo. |
| `ContextoPeticion` | Datos de la petición en curso: la conexión y `jugadorObligatorio()`. |

### 3.4 Servidor TCP

![Clases - Servidor TCP](img/Diagrama_de_clases_Servidor_TCP.png)

*Figura 4. Clases del componente Servidor TCP*

Punto de acceso del proveedor: acepta las conexiones de los jugadores, lee un mensaje por línea y lo entrega al enrutador; también arranca el servidor en el equipo del anfitrión. Se muestran colapsadas `Hospedaje`, `ServidorHospedado`, `ContextoServidor`, `EnrutadorServicios`, `Sobre`, `Tramas` y `Jugador`.

| Clase | Responsabilidad |
|---|---|
| `ParchisServidor` | Realiza `Hospedaje`. Arma el servidor: crea `ContextoServidor` y `EnrutadorServicios`, registra los 4 servicios y levanta `ServidorTcp` (con snapshot si restaura una partida). |
| `ServidorTcp` | Realiza `ServidorHospedado`. Acepta conexiones, mantiene las `ConexionCliente`, `difundir` eventos a todos y emite `LATIDO` cada 5 s. |
| `ConexionCliente` | Hilo por jugador: lee tramas con `Tramas`, llama a `EnrutadorServicios.enrutar` y escribe su cola de salida; recuerda al `Jugador` de esa conexión. |
| `DireccionesLocales` | Lista las direcciones IP del equipo para mostrarlas al anfitrión. |

### 3.5 Enrutador de servicios

![Clases - Enrutador de servicios](img/Diagrama_de_clases_Enrutador_de_servicios.png)

*Figura 5. Clases del componente Enrutador de servicios*

Bus de servicios: entrega cada petición al servicio y a la acción que indica el mensaje. Se muestran colapsadas `ConexionCliente`, `Sobre`, `Jugador`, los cuatro servicios concretos, `ProtocoloException` y `ErrorNegocioException`.

| Clase | Responsabilidad |
|---|---|
| `EnrutadorServicios` | `registrar(Servicio)`, `catalogo()` y `enrutar(Sobre, ConexionCliente)`; convierte `ProtocoloException` y `ErrorNegocioException` en respuestas de error. |
| `Servicio` (interfaz) | Contrato que el enrutador conoce: `nombre()`, `acciones()`, `invocar(...)`. |
| `ServicioBase` (abstracta) | Realiza `Servicio`; guarda el mapa de `Accion` e implementa `invocar` (final). Los cuatro servicios heredan de ella. |
| `Accion` (interfaz) | Una acción ejecutable de un servicio. |
| `ContextoPeticion` | Conexión que hizo la petición y `jugadorObligatorio()`. |

### 3.6 Publicador de eventos

![Clases - Publicador de eventos](img/Diagrama_de_clases_Publicador_de_eventos.png)

*Figura 6. Clases del componente Publicador de eventos*

Emisor de eventos del proveedor: escucha los cambios de la partida y los difunde a todos los jugadores. Se muestran colapsadas `PartidaObserver`, `Partida`, `Partida.Instantanea`, `Jugador`, `ServidorTcp` y `Sobre`; `SnapshotPartida` y `RestauradorPartida` dependen de `Jugador` porque guardan y recuperan a cada jugador de la partida. Además de `PublicadorEventos`, el componente incluye `SnapshotPartida`, `ContextoServidor` y `RestauradorPartida`, que preparan y restauran el estado que viaja en cada evento.

| Clase | Responsabilidad |
|---|---|
| `PublicadorEventos` | Realiza `PartidaObserver`; en `alCambiar` arma un `Sobre` de tipo EVENT con el `SnapshotPartida` y llama a `ServidorTcp.difundir`. |
| `SnapshotPartida` | Convierte la `Partida` en un mapa que viaja dentro del evento. |
| `ContextoServidor` | Estado compartido de los servicios: crea o restaura la `Partida` y le agrega el `PublicadorEventos` como observador. |
| `RestauradorPartida` | Reconstruye la `Partida` (`Partida.Instantanea`) a partir del snapshot cuando cambia el anfitrión. |

### 3.7 Protocolo

![Clases - Protocolo](img/Diagrama_de_clases_Protocolo.png)

*Figura 7. Clases del protocolo*

| Clase | Responsabilidad |
|---|---|
| `Contrato` | Constantes del contrato compartido: `Servicios`, `Acciones`, `Eventos`, `Errores`, `Campos`, `Snapshot` y `VERSION`. |
| `Sobre`, `Sobre.Tipo` | Mensaje inmutable con `v`, `type` (`Sobre.Tipo`: REQUEST, RESPONSE, EVENT), `messageId`, `service`, `action`, `status`, `payload` y `error`. Fábricas `peticion`, `ok`, `error`, `evento`; `aJson`/`deJson`. |
| `Tramas` (`Lector`, `Escritor`) | Un mensaje JSON por línea, con tope de 64 KB. |
| `MiniJson` | Lector y escritor JSON propio, sin librerías externas. |
| `ProtocoloException` | Error con código del contrato. |

El componente Protocolo incluye también el paquete `comun` (ver la sección 7 del diagrama de componentes), porque lo comparten el consumidor y el proveedor: las excepciones `ErrorNegocioException` y `ValidacionException`, que viajan como códigos de error del contrato, y las interfaces `Hospedaje` y `ServidorHospedado`. Sus clases se muestran en el diagrama de la sección [3.12](#312-arranque-y-paquete-común), junto a las clases de arranque que las usan.

### 3.8 Cliente remoto

![Clases - Cliente remoto](img/Diagrama_de_clases_Cliente_remoto.png)

*Figura 8. Clases del cliente remoto*

| Clase | Responsabilidad |
|---|---|
| `SesionCliente` | Fachada que usan los controladores: conectar, hospedar, reconectar y recuperar la partida; agrupa `ClienteTcp`, `ParchisRemoto`, `ReplicaPartida` y el `Hospedaje`. |
| `ParchisRemoto` | Proxy de los servicios: `crearPartida`, `unirse`, `iniciarPartida`, `registrar`, `marcarListo`, `abandonar`, `reanudar`, `lanzarDado`, `moverFicha`, `describir` y `verificarCompatibilidad`. |
| `ClienteTcp` | Conexión TCP: `solicitar` (petición con id y futuro en `pendientes`), `suscribir` oyentes de eventos (`oyentes: List<Consumer<Sobre>>`), ping periódico y detección de caída. |
| `ReplicaPartida`, `ReplicaPartida.Observador` | Copia local de la partida; se actualiza con cada evento y avisa a sus observadores. |
| `PartidaVista` (`JugadorVista`, `FichaVista`) | Vista inmutable de la partida para pintar el tablero. |
| `ResultadoTiro`, `ErrorServicioException`, `HiloUi` | Resultado del tiro, error del contrato y ejecutor del hilo de Swing. |

### 3.9 Controladores

![Clases - Controladores](img/Diagrama_de_clases_Controladores.png)

*Figura 9. Clases del componente Controladores*

Un controlador por caso de uso; cada uno tiene asociaciones con su interfaz de vista, con `Navegador` y con `SesionCliente`.

| Clase | Caso de uso / responsabilidad |
|---|---|
| `ConfigurarPartidaController` | CU1 Configurar Partida: valida datos y hospeda la partida. |
| `RegistroController` | CU2 Registrarse como Jugador. |
| `IniciarPartidaController` | CU3 Iniciar Partida (solo anfitrión). |
| `SolicitarUnirseController` | CU4 Solicitar Unirse. |
| `SolicitudInicioController` | CU5 Solicitar Inicio de Juego; observa la réplica para pasar al tablero. |
| `EjercerTurnoRedController` | CU6 Ejercer Turno; observa la réplica y refresca el tablero. |
| `AbandonarPartidaController` | CU7 Abandonar Partida. |
| `ErroresRed` | Traduce los errores del servidor a mensajes en la vista. |

### 3.10 Vistas

![Clases - Vistas](img/Diagrama_de_clases_Vistas.png)

*Figura 10. Clases de las vistas*

| Clase | Responsabilidad |
|---|---|
| `VistaRegistro`, `VistaConfigurarPartida`, `VistaUnirse`, `VistaSalaEspera`, `VistaTableroRed`, `VistaAbandonarPartida` (interfaces) | Una interfaz pequeña por pantalla; es lo único que conocen los controladores. |
| `Navegador` (interfaz) | Cambio entre pantallas. |
| `Ventana*` (`vista.swing`) | Implementación Swing de cada interfaz; delegan cada acción a su controlador. `VentanaTablero` realiza dos interfaces (`VistaTableroRed` y `VistaAbandonarPartida`). `VentanaInicio` no realiza interfaz: recibe callbacks. |
| `PanelTablero`, `Hueco`, `OyenteFicha` | Dibujo del tablero; avisa la ficha elegida por medio de `OyenteFicha`. |
| `Circulo`, `Campo`, `Estilos`, `Paleta`, `IconoAvatar`, `CoordenadasTablero` | Componentes y utilidades de apoyo. |

### 3.11 MVC del cliente (Ejercer Turno y Abandonar Partida)

![Clases - MVC del cliente](img/Diagrama_de_clases_MVC_del_cliente.png)

*Figura 11. Clases del patrón MVC en el cliente (CU6 y CU7)*

Este diagrama se enfoca en dos casos de uso, CU6 Ejercer Turno y CU7 Abandonar Partida, porque comparten la pantalla del tablero y en ellos se ve el ciclo MVC completo, incluido el aviso del modelo a la vista. Los siete controladores del cliente, con sus vistas, se muestran en el diagrama de la sección [3.9](#39-controladores).

Vista completa del patrón MVC en los dos casos de uso principales: `VentanaTablero` (vista) → `EjercerTurnoRedController` y `AbandonarPartidaController` (controladores) → `SesionCliente` → `ParchisRemoto` (operaciones remotas). `ReplicaPartida` (modelo local) avisa a `EjercerTurnoRedController` y este llama a `VistaTableroRed.mostrarPartida`. Los mensajes de las secuencias de diseño (`lanzarDado`, `moverFicha`, `abandonar`, `mostrarPartida`, `mostrarFichasMovibles`, `mostrarError`, `mostrarFinPartida`, `alCambiar`) existen como operaciones en estas clases.

### 3.12 Arranque y paquete común

![Clases - Arranque y paquete común](img/Diagrama_de_clases_Arranque_y_paquete_comun.png)

*Figura 12. Clases de arranque y del paquete común*

| Clase | Responsabilidad |
|---|---|
| `Main` | Punto de entrada: crea `AppJugador`, `SesionCliente` y `ParchisServidor`. |
| `AppJugador` | Realiza `Navegador`; arma la ventana y el controlador de cada pantalla (raíz de composición). |
| `Hospedaje`, `ServidorHospedado` (interfaces, `comun`) | Permiten que el cliente arranque el servidor sin depender de su implementación (`ParchisServidor` y `ServidorTcp`). |
| `ErrorNegocioException`, `ValidacionException` | Excepciones de negocio y de validación compartidas. |

---

## 4. Patrones aplicados en los diagramas de clases

### 4.1 Modelo-Vista-Controlador (MVC) en la Aplicación del Jugador

| Parte | Clases | Cómo se aplica |
|---|---|---|
| **Modelo** | `ReplicaPartida`, `PartidaVista` (copia en el cliente); el modelo oficial es `modelo.Partida` en el servidor | La réplica guarda el último estado recibido y avisa a sus observadores. |
| **Vista** | Interfaces `vista.Vista*` y ventanas `vista.swing.Ventana*` | Muestran datos y capturan acciones; no contienen reglas. |
| **Controlador** | `controlador.*Controller` | Reciben la acción de la ventana, validan datos simples, piden el servicio por medio de `SesionCliente`/`ParchisRemoto` y le dicen a la vista qué mostrar. |

**Por qué:** separa la interfaz Swing de la lógica de cada caso de uso, permite cambiar las ventanas sin tocar los controladores (solo conocen interfaces) y deja las reglas del juego fuera del cliente, como exige SOA. Se ensambla en `parchis.AppJugador`.

### 4.2 Patrones de diseño (GoF)

| Patrón | Dónde | Por qué / problema que resuelve |
|---|---|---|
| **Observer** (servidor) | Sujeto `Partida` (`agregarObservador`, `notificar`), interfaz `PartidaObserver`, observador `PublicadorEventos` (registrado en `ContextoServidor`) | La partida avisa cada cambio sin conocer la red; el publicador lo convierte en un evento para todos. |
| **Observer** (cliente) | Sujeto `ReplicaPartida`, interfaz `ReplicaPartida.Observador`, observadores `SolicitudInicioController` y `EjercerTurnoRedController` | Los controladores se enteran de los cambios sin consultar la réplica una y otra vez. |
| **Proxy remoto** | `ParchisRemoto` (con `ClienteTcp`) | Los controladores llaman métodos locales (`lanzarDado()`) y el proxy arma la petición, espera la respuesta y verifica el catálogo. |
| **Facade** | `SesionCliente` | Oculta a los controladores la conexión, el proxy, la réplica, el hospedaje del servidor y la reconexión. |
| **Strategy** | `ReglasJuego` ← `ReglasEstandar`, usada por `Partida` | Aísla las reglas del flujo de la partida. Limitación: `Partida` crea `new ReglasEstandar()` en su campo `reglas`, así que la estrategia no se inyecta desde fuera. |
| **Template Method** (parcial) | `ServicioBase.invocar()` (final) | Fija el algoritmo común (buscar la acción, error `ACCION_DESCONOCIDA` si no existe, ejecutarla); cada servicio solo registra sus acciones. No hay métodos abstractos: las variantes entran como `Accion`. |
| **Command** (ligero) | `Accion` y el mapa de acciones de `ServicioBase` | Cada acción es un objeto que se registra con su nombre y se ejecuta al llegar la petición. |
| **Factory Method estático** | `Sobre.peticion/ok/error/evento`, `Tablero.crearCasilla`, `ClienteTcp.conectar` | Construcción controlada de mensajes inmutables y de la casilla correcta. |
| **Memento / Snapshot** | `SnapshotPartida`, `Partida.Instantanea`, `RestauradorPartida` | Envía la partida completa en cada evento y la restaura en un nuevo anfitrión. |

### 4.3 Patrones de integración (SOA)

| Patrón | Dónde | Por qué / problema que resuelve |
|---|---|---|
| **Envelope (sobre)** | `Sobre` | Un solo formato para peticiones, respuestas y eventos. |
| **Request-Reply** | `ClienteTcp.solicitar` → `EnrutadorServicios.enrutar` → `Sobre.ok`/`Sobre.error` | El cliente obtiene un resultado por cada operación. |
| **Correlation Identifier** | `messageId` (`idCliente-secuencia`) y el mapa `ClienteTcp.pendientes` | Empareja cada respuesta con su petición aunque lleguen eventos intercalados. |
| **Publish-Subscribe** | `PublicadorEventos` + `ServidorTcp.difundir`; `ClienteTcp.suscribir` y `ReplicaPartida` | Todos los jugadores se enteran de cada cambio sin preguntar. |
| **Message Router / Service Bus** | `EnrutadorServicios` | Punto único de entrada que entrega cada petición al servicio correcto y uniforma los errores. |
| **Catálogo de servicios** | `ServicioSistema.describir` y `ParchisRemoto.verificarCompatibilidad` | El consumidor descubre y valida lo que ofrece el proveedor. |
| **Service Contract** | `Contrato` | Acuerdo único entre consumidor y proveedor. |
| **Heartbeat** | Evento `LATIDO` de `ServidorTcp` (cada 5 s) y ping de `ClienteTcp` | Detecta conexiones caídas. |

## 5. Principios SOLID

| Principio | Evidencia en los diagramas |
|---|---|
| **S** Responsabilidad única | `ClienteTcp` solo maneja la conexión, `ParchisRemoto` solo arma peticiones, `ReplicaPartida` solo guarda la copia, `PublicadorEventos` solo convierte cambios en eventos, `Tramas` solo lee y escribe líneas; cada controlador atiende un caso de uso. |
| **O** Abierto/cerrado | Un servicio nuevo es otra subclase de `ServicioBase` registrada con `EnrutadorServicios.registrar`, sin modificar el enrutador ni `ServidorTcp`; una variante de reglas es otra implementación de `ReglasJuego`. |
| **L** Sustitución de Liskov | Los cuatro servicios se usan como `Servicio` en el enrutador; `CasillaNormal`, `CasillaSeguro` y `CasillaSalida` se usan como `Casilla` a través de `esSegura()`. |
| **I** Segregación de interfaces | Cada pantalla tiene su propia interfaz pequeña; `VentanaTablero` implementa dos interfaces separadas para dos controladores distintos; `Hospedaje` expone solo `arrancar` y `arrancarRestaurando`. |
| **D** Inversión de dependencias | Los controladores dependen de interfaces de vista y de `Navegador`, no de Swing; `SesionCliente` depende de `Hospedaje`, cuya implementación (`ParchisServidor`) se inyecta en `Main`; el modelo notifica a `PartidaObserver`. Excepción: `Partida` instancia `ReglasEstandar` directamente. |

## 6. Principios GRASP

| Principio | Evidencia en los diagramas |
|---|---|
| **Experto en información** | `Tablero.hayBarrera()`, `Jugador.fichasEnMeta()`, `Ficha.getEstado()`, `Partida.todosListos()`: cada cálculo lo hace la clase que tiene los datos. |
| **Creador** | `Jugador` crea sus 4 `Ficha`; `Tablero` crea sus `Casilla` y `Recorrido`; `Partida` crea `Tablero` y `Dado`; `ContextoServidor` crea la `Partida`; `ParchisServidor` crea y registra los servicios. |
| **Controlador** | Un controlador por caso de uso en el cliente; en el servidor, cada servicio es el punto de entrada de los eventos del sistema. |
| **Bajo acoplamiento** | Cliente y servidor solo comparten `protocolo` y `comun`; las dependencias cruzan por interfaces (`Vista*`, `Navegador`, `Hospedaje`, `PartidaObserver`). |
| **Alta cohesión** | Servicios divididos por tema (sistema, partida, jugador, turno); cada paquete agrupa clases con la misma responsabilidad. |
| **Polimorfismo** | `Casilla.esSegura()`, `ReglasJuego`, `Servicio.invocar`. |
| **Indirección** | `EnrutadorServicios` entre `ConexionCliente` y los servicios; `PublicadorEventos` entre modelo y red; `ParchisRemoto` entre controlador y red. |
| **Fabricación pura** | `EnrutadorServicios`, `PublicadorEventos`, `SnapshotPartida`, `MiniJson`, `Tramas`, `ErroresRed`: no son conceptos del dominio y mantienen limpio el modelo. |
| **Variaciones protegidas** | `Contrato` y `Sobre` protegen a ambos lados de cambios en el protocolo; `Hospedaje`, de cambios en el servidor; `ReglasJuego`, de cambios en las reglas. |
