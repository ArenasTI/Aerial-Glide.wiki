# Aerial Glide

---

## 1. Introducción

### 1.1 Objetivo

El objetivo de este proyecto es desarrollar una versión personalizada del popular juego Flappy Bird en red. Este videojuego será programado en Java utilizando la versión 8 update 241 e integrará el framework LibGdx en su versión 1.12.1. El propósito del proyecto es adquirir habilidades de investigación y aprendizaje autónomo aplicando los conocimientos adquiridos en la materia para desarrollar un videojuego completo. A través de este proyecto, se espera poder explorar y dominar el uso de LibGdx, una herramienta clave para el desarrollo de juegos en Java.

Se desea lograr que al finalizar el proyecto se cumplan todos los objetivos propuestos, resultando en un videojuego funcional y atractivo. Este proyecto nos permitirá aplicar de manera práctica los conocimientos de programación vistos en la materia, desarrollo en red y diseño de juegos, fomentando tanto la creatividad como las habilidades técnicas.

### 1.2 Alcance

El alcance del proyecto "Flappy Bird" involucra la creación del juego utilizando las tecnologías mencionadas, incluyendo tanto la versión de un jugador como la versión multijugador (en red). En términos de contenido y funcionalidades, el alcance se define de la siguiente manera:

#### 1.2.1 Alcance deseable

* La creación de diferentes niveles con distintas dificultades.
* Implementación de personajes jugables personalizables.
* **Interfaz intuitiva**: Atractiva, fluida, con buena música y baja latencia.
* Inclusión de varios escenarios con gráficos únicos.
* Adición de efectos sonoros y música de fondo.

#### 1.2.2 Alcance mínimo

* Un nivel básico.
* Un personaje jugable con habilidades básicas.
* Un escenario básico con gráficos simples.
* Menú principal con opciones básicas.
* Efectos sonoros esenciales.

---

## 2. Temas a investigar

**Uso de Intellig IDEA**: Arquitectura, renderizado de gráficos 2D, manejo de entradas.

**Gráficos y Sprites**: Investigar recursos y técnicas para crear o adquirir sprites y tilesets que se adapten al estilo visual del juego.

**Animaciones**: Aprender a crear y gestionar animaciones de personajes y elementos dentro del juego.

**Bancos de Sonido**: Identificar recursos donde se puedan obtener música y efectos sonoros libres de derechos o con las licencias adecuadas.

---

## 3. Descripción de la propuesta

### 3.1 Concepto del juego

El juego se llama "Flappy Bird". Es un videojuego de desplazamiento lateral en el que el jugador controla un pájaro, tratando de volar entre columnas de tubos verdes sin tocar los obstáculos. La trama del juego es simple y adictiva, diseñada para proporcionar una experiencia de juego rápida y desafiante. El objetivo principal es obtener la mayor cantidad de puntos posible, que se gana pasando a través de los espacios entre los tubos.
En Flappy Bird, el jugador asume el papel de un pequeño pájaro que debe navegar a través de un interminable número de obstáculos. No hay un final definido en el juego; se trata de superar la puntuación más alta anterior. La simplicidad del concepto y la alta dificultad han sido claves en la popularidad del juego.

### 3.2 Vista y aspecto gráfico

**Flappy Bird** se presenta con una vista lateral en 2D con gráficos simples pero coloridos. El juego utiliza un estilo de pixel art que es tanto nostálgico como visualmente atractivo. El diseño gráfico es minimalista, con un fondo estático que representa un cielo azul, a veces adornado con nubes o una ciudad lejana para variar el ambiente.

### 3.3 Controles del juego

* Saltar: Espacio
* Pausa: Esc

---

## 4. Multijugador y mecánicas

La funcionalidad multijugador en Flappy Bird permitirá a dos jugadores competir en tiempo real. Ambos jugadores verán a sus personajes en la pantalla al mismo tiempo y competirán para ver quién puede sobrevivir más tiempo esquivando los obstáculos.

* **Eliminación**: El juego continúa hasta que uno de los jugadores choca con un obstáculo (un tubo o el suelo). El jugador que sobreviva más tiempo es declarado el ganador de la partida.
* **Competición en tiempo real**: Los dos jugadores juegan simultáneamente y pueden ver el progreso del otro en sus pantallas. Cada jugador controla su propio pájaro y compite para pasar por los espacios entre los tubos sin chocar.

---

## 5. Aporte

* **Multijugador competitivo** (a diferencia de Flappy Bird, que solo tiene niveles compartibles).
* **Personajes personalizados** no presentes en la franquicia original.
* **Sistema de clasificación** con recompensas por rendimiento.
* **Cambio de modo de juego**: personajes, velocidades distintas.

---

> [[Volver al inicio del repositorio](https://github.com/ArenasTI/Aerial-Glide)