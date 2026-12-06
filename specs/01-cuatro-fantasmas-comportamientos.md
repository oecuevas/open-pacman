# SPEC 01 — Cuatro fantasmas con comportamientos distintos

> **Status:** Implemented
> **Depends on:** —
> **Date:** 2026-12-05
> **Objective:** Añadir dos fantasmas al juego para tener cuatro, cada uno con un comportamiento de persecución distinto, manteniendo a Blinky como el perseguidor agresivo directo.

## Por qué este spec

El juego actual solo define 2 fantasmas (`hunter` greedy Manhattan y `random`), aunque el render ya soporta 4 colores por índice. Se quiere completar el elenco clásico de Pac-Man con 4 personalidades distinguibles, sin ampliar el alcance a power pellets ni a modos scatter.

## Scope

**In:**

- `GHOST_STARTS` pasa de 2 a 4 entradas, cada una con un `kind` distinto y posición en la pen.
- `decideGhost` implementa los 4 comportamientos (Blinky, Pinky, Inky, Clyde) según el `kind`.
- Velocidad `0.1` para todos los fantasmas.
- Salida escalonada de la pen (no salen los 4 a la vez).
- Render: se asigna `kind` fijo por índice para que color y comportamiento coincidan (los 4 colores ya existen).

**Out of scope (para specs futuros):**

- Power pellets y modo frightened (fantasmas comibles).
- Modo scatter (ir a esquinas).
- Escalada de agresividad por nivel.
- Cambios de layout del laberinto.
- Pathfinding BFS (se mantiene greedy Manhattan).

## Modelo de datos

```js
// maze.js
const GHOST_STARTS = [
  { x: 12, y: 14, kind: 'blinky', home: { x: 25, y: 0  } }, // rojo    - persigue directo (agresivo)
  { x: 13, y: 14, kind: 'pinky',  home: { x: 2,  y: 0  } }, // rosa    - embosca 4 celdas adelante
  { x: 14, y: 14, kind: 'inky',   home: { x: 27, y: 30 } }, // cyan    - vector entre blinky y pacman
  { x: 15, y: 14, kind: 'clyde',  home: { x: 0,  y: 30 } }, // naranja - persigue si lejos, huye si cerca
];
```

```js
// game.js - estado por fantasma (campos nuevos marcados)
{
  x, y, dir, speed, kind,
  home: { x, y },        // esquina de referencia (clyde)
  released: false,       // ya salio de la pen
  releaseDots: number,   // dots comidos a partir de los cuales sale
}
```

```js
// game.js - estado de partida (campo nuevo)
{
  // ...existentes...
  dotsEaten: 0,          // para controlar la salida escalonada
}
```

**Comportamientos (target en cada celda alineada):**

- `blinky`: target = posición de Pac-Man (redondeada). Elegir la dirección que minimiza la distancia Manhattan al target (greedy).
- `pinky`: target = 4 celdas por delante de Pac-Man en su dirección actual; si Pac-Man está detenido, usar su última dirección (default `left`).
- `inky`: target = posición de Pac-Man + (posición de Pac-Man − posición de Blinky) × 2. Requiere referencia a Blinky (buscar por `kind === 'blinky'`; fallback al primer fantasma).
- `clyde`: si la distancia Manhattan a Pac-Man es > 8, target = Pac-Man; si es ≤ 8, target = su `home`.

**Salida escalonada:** cada fantasma tiene `releaseDots` (blinky 0, pinky 10, inky 20, clyde 30). Mientras `dotsEaten < releaseDots`, el fantasma no se mueve (permanece en la pen). Al cumplirse, `released = true` y empieza a moverse.

## Plan de implementación

1. Actualizar `GHOST_STARTS` en `maze.js` a 4 entradas con `kind` y `home`.
2. En `createGame()` (game.js), mapear `GHOST_STARTS` incluyendo `home`, `released: false` y `releaseDots` según el orden/índice; añadir `dotsEaten: 0` al estado.
3. En `movePacman`, al comer un dot, incrementar `game.dotsEaten` además de `dotsRemaining--`.
4. Refactorizar `decideGhost` para calcular un `target` según `g.kind` y elegir la dirección greedy que lo minimiza (Manhattan). Extraer helper `ghostTarget(game, g)`.
5. En `moveGhost`, si `!g.released`: evaluar `game.dotsEaten >= g.releaseDots`; si no, `return` (no se mueve). Si sí, marcar `released = true` y continuar.
6. Actualizar `resetPositions` para restaurar `released = false` y `dotsEaten = 0` (para que la salida vuelva a ser escalonada tras perder una vida).
7. Verificar que `render.js` ya pinta los 4 por índice con `GHOST_COLORS` (no requiere cambios).
8. Prueba manual: iniciar partida, observar 4 fantasmas con colores y comportamientos distintos, Blinky persiguiendo directo.

## Criterios de aceptación

- [ ] Al iniciar la partida aparecen 4 fantasmas en la pen.
- [ ] Cada fantasma tiene un `kind` distinto (`blinky`, `pinky`, `inky`, `clyde`) asignado por índice.
- [ ] Blinky persigue a Pac-Man eligiendo la dirección que minimiza la distancia Manhattan en cada celda.
- [ ] Pinky se dirige a la celda 4 pasos por delante de Pac-Man.
- [ ] Inky se dirige al punto simétrico de Blinky respecto a Pac-Man (vector ×2).
- [ ] Clyde persigue a Pac-Man si está a más de 8 celdas; si está a 8 o menos, se dirige a su esquina.
- [ ] Todos los fantasmas tienen velocidad `0.1`.
- [ ] La salida de la pen es escalonada (no salen los 4 a la vez).
- [ ] Al perder una vida y resetear, los fantasmas vuelven a la pen con salida escalonada.
- [ ] No se añadieron power pellets, modo frightened ni scatter.
- [ ] El juego carga sin errores en consola y se puede ganar/perder.

## Decisiones tomadas y descartadas

- **Sí:** 4 arquetipos clásicos con Blinky como perseguidor agresivo directo.
- **No:** BFS/pathfinding. Se mantiene greedy Manhattan (suficiente y más simple).
- **Sí:** velocidad `0.1` para todos (consistencia de alineación en celdas).
- **Sí:** salida escalonada por dots comidos (thresholds 0/10/20/30).
- **No:** power pellets, modo frightened, modo scatter (spec aparte).
- **Sí:** color por índice ya implementado en `render.js`; `kind` fijo por posición en `GHOST_STARTS`.
- **Sí:** Inky busca a Blinky por `kind` con fallback al primer fantasma.

## Riesgos identificados

| Riesgo | Mitigación |
| --- | --- |
| Inky depende de Blinky; si cambia el orden o falta, se rompe | Buscar por `kind === 'blinky'` con fallback al primer fantasma |
| Pinky cuando Pac-Man está detenido (sin dirección) | Usar última dirección conocida; default `left` |
| Cálculo Manhattan no considera el túnel wrap | Aceptable; comportamiento ligeramente impreciso solo en la fila del túnel |
| Colisiones simultáneas de varios fantasmas | El loop actual rompe tras la primera; `resetPositions` restaura todo |
| `dotsEaten` al resetear puede desincronizar salida escalonada | Resetear `dotsEaten = 0` en `resetPositions` |

## Lo que NO está en este spec

- Power pellets, modo frightened, modo scatter.
- Escalada de agresividad por nivel.
- Cambios de layout del laberinto.
- Pathfinding BFS.
