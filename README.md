# 🎯 Rayuela 3D — Juego Tradicional Interactivo

Juego 3D interactivo de la tradicional **Rayuela** (Hopscotch) desarrollado con **Three.js** y **GSAP**.

## 🎮 Cómo Jugar

### Fase 1: ¿Quién empieza?
- Presiona **ESPACIO** para lanzar tu piedra hacia la casilla 10
- La distancia depende del nivel de la barra de poder
- El oponente (IA) lanza su piedra con fuerza aleatoria
- ¡Quien quede más cerca de la casilla 10, empieza!

### Fase 2: Saltando la Rayuela
- **Tu turno:** Mantén **ESPACIO** y suéltalo cuando la barra esté en la **zona verde**
  - ✅ Acierto → Tu personaje salta a la siguiente casilla
  - ❌ Fallo → Pierdes el turno
- **Turno de la IA:** La IA tiene 75% de probabilidad de éxito en cada salto

### Fase 3: Victoria
- ¡El primero en recorrer todas las casillas (1-10) gana!

## 🛠️ Tecnologías
- **Three.js** — Motor 3D WebGL
- **GSAP** — Animaciones de salto
- **JavaScript Vanilla** — Lógica de estados
- **HTML/CSS** — Interfaz de usuario

## 🌐 Demo
🔗 [Jugar Rayuela 3D](https://alex-trejo.github.io/Rayuela/)

## 📁 Estructura
```
├── index.html    # Juego completo (archivo único)
└── README.md     # Documentación
```

## 🎨 Características
- Escena 3D con pasto, árboles y flores decorativas
- Patrón clásico de rayuela con 10 casillas numeradas
- Personajes con ojos y animación idle
- Barra de poder con zona verde de éxito
- IA con comportamiento probabilístico
- Sombras y efectos de iluminación realistas
- Totalmente responsivo

---
*Proyecto para la materia de Interculturalidad — Semestre IX*
