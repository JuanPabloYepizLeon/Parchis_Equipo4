# Parchís en red – Equipo 4

Juego de Parchís para **2 a 4 jugadores en red local**, hecho en Java con Swing. Es el proyecto de equipo de Arquitectura de Software (ITSON).

## Estilo arquitectónico: SOA

Se usa una **arquitectura orientada a servicios**:

- **Proveedor de servicios:** el jugador anfitrión levanta un servidor TCP. Ese servidor ofrece los servicios **Sistema, Partida, Jugador y Turno**.
- **Canal:** los mensajes viajan en formato JSON por TCP. Un **enrutador de servicios** entrega cada petición al servicio que le corresponde.
- **Consumidores:** la aplicación de cada jugador (vistas, controladores y cliente remoto) consume esos servicios.
- **Difusión:** el **publicador de eventos** avisa a todos los jugadores de cada cambio de la partida.

## Documentación de la entrega

| Entregable | Ubicación |
|---|---|
| Documento 4+1 (PDF) | [docs/Entregables/Documento_4mas1/Parchis_Equipo4_Arquitectura_4+1.pdf](docs/Entregables/Documento_4mas1/Parchis_Equipo4_Arquitectura_4+1.pdf) |
| Modelo StarUML | [docs/Entregables/StarUML/Proyecto_Parchis_Equipo4.mdj](docs/Entregables/StarUML/Proyecto_Parchis_Equipo4.mdj) |
| Diagrama conceptual | [docs/Entregables/Diagrama_Conceptual](docs/Entregables/Diagrama_Conceptual/Diagrama_Conceptual_Arquitectura.md) |
| Diagrama de despliegue | [docs/Entregables/Diagrama_Despliegue](docs/Entregables/Diagrama_Despliegue/Diagrama_Despliegue.md) |
| Diagrama de componentes | [docs/Entregables/Diagrama_Componentes](docs/Entregables/Diagrama_Componentes/Diagrama_Componentes.md) |
| Diagramas de paquetes | [docs/Entregables/Diagrama_Paquetes](docs/Entregables/Diagrama_Paquetes/Diagrama_Paquetes.md) |
| Diagramas de clases | [docs/Entregables/Diagrama_Clases_Componentes](docs/Entregables/Diagrama_Clases_Componentes/Diagrama_Clases_Componentes.md) |
| Secuencia: dato de un jugador a los demás | [docs/Entregables/Diagrama_Secuencia_Comunicacion](docs/Entregables/Diagrama_Secuencia_Comunicacion/Diagrama_Secuencia_Comunicacion.md) |
| Secuencias por componente | [docs/Entregables/Diagrama_Secuencia_Componentes](docs/Entregables/Diagrama_Secuencia_Componentes/Diagrama_Secuencia_Componentes.md) |
| Video demostrativo | [Carpeta del video en Google Drive](https://drive.google.com/drive/folders/1lfjuRzIlAiudlmEY6KaqtUj1FxV-0iZ0?usp=sharing) |

## Requisitos

- **Java 23 o superior** (JDK 23 para compilar, o JRE/JDK 23 solo para ejecutar el `.jar`). No usa bibliotecas externas.
- Todas las computadoras deben estar en la **misma red local** (cable o Wi-Fi). Para probar en una sola computadora, abre el programa varias veces y usa la IP `127.0.0.1`.
- Un **puerto TCP libre** en el anfitrión, por ejemplo `5000`. El firewall debe permitir que Java reciba conexiones en ese puerto.

Para revisar tu versión de Java:

```
java -version
```

## Cómo arrancar el juego

### Opción A: con el `.jar` ya compilado

1. Descarga `Parchis_Equipo4.jar` de la sección **Releases** del repositorio.
2. En cada computadora, abre una terminal en la carpeta del `.jar` y ejecuta lo siguiente. El nombre es opcional y solo aparece en el título de la ventana.

```
java -jar Parchis_Equipo4.jar NombreDelJugador
```

### Opción B: desde el código con Apache NetBeans

1. Clona el repositorio:

```
git clone https://github.com/JuanPabloYepizLeon/Parchis_Equipo4.git
```

2. Abre la carpeta como proyecto en **Apache NetBeans**, con JDK 23 configurado.
3. Ejecuta el proyecto con **Run** (la clase principal es `main.Main`).
4. Para generar el `.jar`, usa **Clean and Build**. Queda en `dist/Parchis_Equipo4.jar`.

## Cómo jugar

1. **Anfitrión:** elige **Crear Partida**, escribe el puerto y el máximo de jugadores (de 2 a 4) y pulsa **Crear partida**. Después comparte con los demás la dirección IP y el puerto que muestra el juego.
2. **Anfitrión:** regístrate con nombre, color y avatar, y pulsa **Confirmar**.
3. **Demás jugadores:** elige **Unirse a Partida**, escribe la IP y el puerto del anfitrión y pulsa **Unirse**. Luego regístrate con nombre, color y avatar (los colores atenuados ya están ocupados).
4. En la sala de espera, cada jugador pulsa **Marcar como Listo**. Cuando todos están listos (mínimo 2), el anfitrión pulsa **Iniciar Partida**.
5. En el tablero, el jugador en turno pulsa **Lanzar Dado** y elige la ficha que va a mover. Para salir de la partida, pulsa **Abandonar Partida**.

## Estructura del código

| Paquete | Contenido |
|---|---|
| `main` | Punto de entrada (`Main`). |
| `parchis` | Arranque de la aplicación del jugador. |
| `vista`, `vista.swing` | Pantallas Swing (consumidor). |
| `controlador` | Controladores MVC (consumidor). |
| `cliente` | Cliente remoto que consume los servicios por TCP. |
| `protocolo`, `comun` | Mensajes JSON y utilidades compartidas. |
| `servidor` | Servidor TCP, enrutador de servicios y publicador de eventos (proveedor). |
| `servidor.servicios` | Servicios Sistema, Partida, Jugador y Turno. |
| `modelo` | Reglas y entidades del juego. |

## Equipo 4

- Marlenne Lizeth Álvarez Soto
- Karla Paola Flores López
- Erik Andrés Guzmán Meraz
- Ammi Sarai Rincón Aldaco
- Juan Pablo Yepiz León
