# Collision Detection: Flappy Bird (Algorithm #18)

An interactive web-based implementation of **Flappy Bird** built with **HTML5 Canvas, CSS, and JavaScript** to demonstrate the **Axis-Aligned Bounding Box (AABB) Collision Detection** algorithm alongside a progressive 4-stage difficulty system.

---

## Project Overview
* **Course / Topic:** Algorithms — Algorithm #18 (Collision Detection)
* **Core Technique:** AABB (Axis-Aligned Bounding Box) Bounding-Box Intersection
* **Platform:** Interactive Web Application (`index.html`) with visual hitbox debugging

---

## How the Algorithm Works (`AABB Collision Detection`)
Instead of checking pixel-by-pixel shapes, each game entity (the bird and each top/bottom pipe) is represented as an axis-aligned rectangle defined by `(x, y, width, height)`.

In every frame, `checkAABBCollision(rect1, rect2)` evaluates four mathematical overlap conditions:

```javascript
function checkAABBCollision(rect1, rect2) {
    return (
        rect1.x < rect2.x + rect2.width &&
        rect1.x + rect1.width > rect2.x &&
        rect1.y < rect2.y + rect2.height &&
        rect1.y + rect1.height > rect2.y
    );
}
