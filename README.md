# Retro Racer

A retro-styled driving game built using pure HTML5 Canvas, CSS, and JavaScript. The project demonstrates the core stages of the 3D graphics pipeline inside a 2D canvas environment.

## 🏁 Graphics Pipeline Implementation

The codebase is structured to clearly illustrate three fundamental stages of rendering:

* **Application Stage:** Manages game state, updates player/rival positions, registers inputs, handles delta scoring, and evaluates AABB collision boxes.
* **Geometry Stage:** Translates object-space vertices (local coordinates) into screen-space coordinates using 2D transformation models.
* **Rasterization Stage:** Processes transformed vertices and geometric primitives, filling pixels on the frame buffer via Canvas 2D context drawing commands.

## 🚀 Live Demo

Play the game directly in your browser:
[https://jessembugua.github.io/retroRacer/retro_racer.html](https://jessembugua.github.io/retroRacer/retro_racer.html)

## 🎮 Controls

* **Left Arrow / A:** Move Left
* **Right Arrow / D:** Move Right
* **Spacebar / Screen Tap:** Start / Restart Game
