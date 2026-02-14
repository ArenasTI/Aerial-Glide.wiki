# Aerial Glide

---

## 1. Introducción

### 1.1 Objetivo

Desarrollar un videojuego multijugador en red de plataformas rítmo en 2D para PC, inspirado en Flappy Bird. Los jugadores competirán en línea saltando osbtaculos y pasando por el medio con el fin de no chocarse con ningun tubo. Gana quien logre una mayor puntuación, osea el que muera primero es el que pierde. El juego se desarrollará en Java con Intellig IDEA.

### 1.2 Alcance

El proyecto Aerial Glide tendrá modo de un jugador y multijugador. Se desarrollará en Java 8 utilizando Intellig IDEA.

#### 1.2.1 Alcance deseable

* **Jugabilidad multijugador**: Competencia en tiempo real entre jugadores.
* **Modos de juego**: Modo práctica (sin penalizaciones) y modo normal (reinicio al fallar).
* **Interfaz intuitiva**: Atractiva, fluida, con buena música y baja latencia.
* **Variedad de skins**: Diferentes aspectos para el personaje.

#### 1.2.2 Alcance mínimo

* Modo multijugador básico con 2 jugadores en tiempo real.
* Un personaje jugable con animaciones simples.
* Dar por ganador automáticamente a un jugador cuando el otro muere.
* Menú principal con opciones básicas.
* Una interfaz gráfica intuitiva.

---

## 2. Temas a investigar

### Bibliotecas y frameworks

* Uso de Intellig IDEA: arquitectura, renderizado de gráficos 2D, manejo de entradas.

### Redes y sincronización

* Comunicación entre jugadores con sockets TCP/UDP.
* Sincronización en tiempo real con baja latencia.

### Recursos visuales

* Búsqueda o creación de sprites.
* Animaciones simples para personajes y entorno.

### Música y sonidos

* Selección de buena música.
* Sincronización entre ritmo y eventos del juego.

### Gestión del proyecto

* Uso de Git y ramas por funcionalidad.
* Commits frecuentes con buenas descripciones.

---

## 3. Descripción de la propuesta

### 3.1 Concepto del juego

Juego de plataformas en 2D con competencia en línea. Los jugadores deben tener reflejos para esquivar obstáculos. El último en morir gana.

### 3.2 Vista y aspecto gráfico

* Una interfaz gráfoca minimalista y funcional.
* Obstáculos animados.
* Personajes con animaciones fluidas.

### 3.3 Controles del juego

* Saltar: Espacio / Flecha arriba
* Pausa: Esc

---

## 4. Multijugador y mecánicas

* **Salto**: Evitar obstáculos.
* **Carrera en línea**: Gana quien muera último.

---

## 5. Aporte

* **Multijugador competitivo** (a diferencia de Flappy Bird, que solo tiene niveles compartibles).
* **Personajes personalizados** no presentes en la franquicia original.
* **Sistema de clasificación** con recompensas por rendimiento.
* **Cambio de modo de juego**: personajes, velocidades distintas.

---

> [[Volver al inicio del repositorio](https://github.com/ArenasTI/Aerial-Glide)