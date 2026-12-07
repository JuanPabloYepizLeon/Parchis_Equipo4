# Vista física: diagrama de despliegue

**Proyecto:** Parchís en red para 2 a 4 jugadores
**Equipo:** Equipo 4
**Materia:** Arquitectura de Software
**Estilo arquitectónico asignado:** Arquitectura Orientada a Servicios (SOA)

---

## 1. Propósito del documento

Este documento presenta la vista física del Parchís. Muestra **en qué equipos se instala el sistema**, **qué se ejecuta en cada uno**, **cómo se comunican** y **qué se necesita instalar en cada equipo** para jugar.

Al final se explican las decisiones que se tomaron al desplegar el estilo SOA en una red local.

## 2. Diagrama de despliegue

![Diagrama de despliegue](img/Diagrama_de_despliegue.png)

Diagrama de despliegue del Parchís. Fuente: modelo StarUML `Proyecto_Parchis_Equipo4.mdj`, paquete "Vista Física / Despliegue", diagrama "Diagrama de despliegue".

### Cómo leer el diagrama

- **Cajas tridimensionales «dispositivo»:** son las computadoras físicas donde se instala el juego.
- **Cajas tridimensionales «entorno de ejecución»:** son el software que ejecuta el programa dentro de cada computadora (la máquina virtual de Java).
- **Hoja con esquina doblada:** es el artefacto, es decir, el archivo que se instala (`Parchis_Equipo4.jar`).
- **Componentes «consumidor» y «proveedor de servicios»:** son las partes del sistema que el artefacto pone en marcha. Su estereotipo indica su papel en SOA.
- **Flechas punteadas «manifest»:** indican que el artefacto contiene e implementa ese componente.
- **Línea continua «red local»:** es el camino de comunicación entre las computadoras. Los números de sus extremos (1 y 1..3) dicen cuántos equipos participan de cada lado.
- **Notas:** aclaran el puerto, la cantidad de jugadores y los requisitos de cada nodo.

## 3. Nodos del diagrama

| Nodo | Tipo | Qué contiene | Papel en SOA |
|---|---|---|---|
| **Computadora del anfitrión** | «dispositivo» | Máquina virtual de Java con el artefacto `Parchis_Equipo4.jar`, que pone en marcha la Aplicación del Jugador y el Servidor. | Hospeda al **proveedor de servicios** y también a un **consumidor**. |
| **Computadora de jugador** | «dispositivo» | Máquina virtual de Java con el mismo `Parchis_Equipo4.jar`, que solo pone en marcha la Aplicación del Jugador. | Hospeda a un **consumidor de servicios**. |
| **Máquina virtual de Java** | «entorno de ejecución» | Está dentro de cada computadora y ejecuta el artefacto. | Plataforma donde corren el consumidor y el proveedor. |
| **Parchis_Equipo4.jar** | Artefacto | Programa del juego. Es el mismo archivo en todas las computadoras. | Contiene al consumidor y al proveedor. |

### 3.1 Computadora del anfitrión

Es la computadora del jugador que **crea la partida**. Solo hay una por partida.

| Elemento | Responsabilidad |
|---|---|
| Aplicación del Jugador «consumidor» | Permite al anfitrión jugar como cualquier otro jugador: muestra las pantallas y pide los servicios al servidor. |
| Servidor «proveedor de servicios» | Ofrece los servicios Sistema, Partida, Jugador y Turno. Aplica las reglas del Parchís, guarda la partida oficial y avisa a todos los jugadores cuando la partida cambia. |

El servidor se pone en marcha cuando el anfitrión crea la partida. Escucha en el **puerto TCP que el anfitrión elige** en ese momento, y el juego le muestra el puerto y las direcciones IP de su computadora para que las comparta con los demás. La Aplicación del Jugador del anfitrión se conecta a su propio servidor dentro de la misma computadora (conexión **TCP localhost**).

### 3.2 Computadora de jugador

Representa a cada uno de los **demás participantes**: puede haber de **una a tres**. Cada una tiene instalado el mismo `Parchis_Equipo4.jar`, pero solo usa la **Aplicación del Jugador**, que consume los servicios del servidor del anfitrión. No ejecuta ningún servidor, salvo que tenga que reemplazar al anfitrión (ver sección 4.3).

## 4. Comunicaciones entre los nodos

### 4.1 Caminos de comunicación

| Comunicación | Entre | Medio | Descripción |
|---|---|---|---|
| **TCP localhost** | Aplicación del Jugador → Servidor, dentro de la computadora del anfitrión | Conexión TCP a la dirección local de la misma computadora | El anfitrión usa el juego igual que los demás: sus acciones viajan al servidor como mensajes, aunque estén en el mismo equipo. |
| **Red local** «red local» | Computadora del anfitrión (1) ↔ Computadoras de jugador (1..3) | TCP/IP sobre la red local (cable o Wi-Fi) | Cada jugador se conecta a la dirección IP y al puerto del anfitrión. La conexión queda abierta toda la partida. |

### 4.2 Qué viaja por la red

Todas las comunicaciones usan el mismo **contrato de servicios**. Cada mensaje es un texto **JSON en una línea**.

| Mensaje | Dirección | Para qué sirve |
|---|---|---|
| Petición | Computadora de jugador → Computadora del anfitrión | Pide una acción de un servicio, por ejemplo unirse a la partida, lanzar el dado o mover una ficha. |
| Respuesta | Computadora del anfitrión → jugador que preguntó | Devuelve el resultado (OK) o el motivo del error. |
| Evento | Computadora del anfitrión → todas las computadoras | Avisa que la partida cambió y lleva la copia actualizada de la partida. |
| Latido | Computadora del anfitrión → todas las computadoras, cada 5 segundos | Mantiene viva la conexión. Si un jugador pasa 15 segundos sin recibir nada, da la conexión por caída. |

### 4.3 Si se cae el anfitrión

Como todas las computadoras tienen el mismo programa, cualquiera puede convertirse en anfitrión. Si la computadora del anfitrión se desconecta, la primera computadora de jugador en la lista de candidatos levanta un servidor nuevo, en el mismo puerto y con la última copia de la partida. Las demás se vuelven a conectar a ella.

### 4.4 Limitación de jugadores

**Para jugar se necesitan al menos 2 jugadores** (el anfitrión y al menos una computadora de jugador) y **como máximo 4**. El sistema hace cumplir esta regla:

- Al crear la partida, el máximo de jugadores debe estar entre 2 y 4.
- La partida solo se puede iniciar si hay al menos 2 jugadores registrados y todos están listos.
- Si durante el juego solo queda un jugador activo, la partida termina y ese jugador gana.

## 5. Requerimientos de instalación en cada nodo

| Requerimiento | Computadora del anfitrión | Computadora de jugador |
|---|---|---|
| **Sistema operativo** | Windows, Linux o macOS con entorno gráfico (la interfaz es de escritorio). | Igual que el anfitrión. |
| **Java** | Java 23 o superior (el proyecto se compila con JDK 23, por eso el diagrama dice «JDK 23»). | La misma versión de Java que el anfitrión. |
| **Programa** | `Parchis_Equipo4.jar`. | El mismo `Parchis_Equipo4.jar`. |
| **Bibliotecas externas** | Ninguna: solo se usa la biblioteca estándar de Java. | Ninguna. |
| **Red** | Conexión a la red local (cable o Wi-Fi). | Conexión a la **misma** red local que el anfitrión. |
| **Puerto** | Un puerto TCP libre, elegido al crear la partida. El firewall debe permitir que Java reciba conexiones en ese puerto. | Debe poder llegar a la dirección IP y al puerto del anfitrión. |
| **Datos para conectarse** | Comparte su dirección IP y el puerto con los demás. | Conoce la dirección IP y el puerto del anfitrión. |

### 5.1 Herramientas para generar el programa

| Herramienta | Uso |
|---|---|
| **JDK** | Compilar el código y generar `Parchis_Equipo4.jar`. |
| **Apache NetBeans** | Abrir, compilar y ejecutar el proyecto con JDK 23. |
| **StarUML** | Abrir y editar el modelo `Proyecto_Parchis_Equipo4.mdj`, donde está el diagrama de despliegue. |
| **Git** | Obtener el código del repositorio. |

## 6. Decisiones tomadas y su justificación

- **El proveedor se hospeda en la computadora de un jugador.**
   - Decisión: no hay un servidor dedicado. La computadora del anfitrión ejecuta el servidor y también su propia aplicación de jugador.
   - Por qué: el juego se usa en una red local entre amigos. Así no hace falta instalar ni mantener una máquina aparte.

- **Un solo artefacto para todos los nodos.**
   - Decisión: todas las computadoras instalan el mismo `Parchis_Equipo4.jar`, que contiene tanto al consumidor como al proveedor.
   - Por qué: la instalación es igual en todos los equipos y cualquiera puede ser anfitrión o reemplazarlo si se cae.

- **El anfitrión también consume los servicios por TCP.**
   - Decisión: la Aplicación del Jugador del anfitrión no llama al servidor directamente: le envía mensajes por una conexión TCP local.
   - Por qué: todos los jugadores, incluido el anfitrión, siguen el mismo contrato y el mismo camino. Ninguno tiene ventaja ni un trato especial.

- **Comunicación por TCP/IP en red local con mensajes JSON.**
   - Decisión: las computadoras se comunican por TCP dentro de la red local, con un mensaje JSON por línea.
   - Por qué: TCP asegura que los mensajes lleguen completos y en orden, lo que es importante en un juego por turnos. JSON es texto legible y fácil de revisar.

- **Puerto elegido por el anfitrión.**
   - Decisión: el puerto no es fijo; el anfitrión lo escribe al crear la partida.
   - Por qué: evita choques con otros programas que ya usen un puerto, y permite tener varias partidas en la misma red.

- **Relación de 1 a 1..3.**
   - Decisión: un anfitrión con una a tres computadoras de jugador.
   - Por qué: el Parchís se juega de 2 a 4 personas. El anfitrión cuenta como uno de los jugadores.

## 7. Notas del diagrama

- En el diagrama se dibuja una sola Computadora de jugador para no repetir; la multiplicidad **1..3** indica cuántas puede haber.
- El Servidor no es un equipo aparte: es un componente que corre dentro de la computadora del anfitrión.
- La máquina virtual de Java aparece como «JDK 23» porque el proyecto se compila y ejecuta con Java 23.
- El diagrama se elaboró en StarUML y forma parte del archivo `Proyecto_Parchis_Equipo4.mdj`, en la Vista Física.
