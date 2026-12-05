<p align="center"><b>Español</b> · <a href="README.en.md">English</a></p>

<a href="https://virtuanista.github.io/parkour-template/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/hero-oscuro.webp">
    <img src="docs/hero-claro.webp" width="100%" alt="Captura de Parkour Template jugándose en el navegador">
  </picture>
</a>

<div align="center">

# Parkour Template

**Tu juego de parkour empieza aquí: plantilla abierta en tercera persona para el navegador.**

[![Jugar](https://img.shields.io/badge/Jugar-en_el_navegador-2ea44f?style=flat-square)](https://virtuanista.github.io/parkour-template/)
[![Licencia MIT](https://img.shields.io/badge/licencia-MIT-blue?style=flat-square)](LICENSE)
![three.js](https://img.shields.io/badge/three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646cff?style=flat-square&logo=vite&logoColor=white)

</div>

Un proyecto original listo para que cualquiera lo use entero: código, nivel, maniquí, animación, interfaz y pruebas. Puedes copiarlo, modificarlo y publicarlo, también con fines comerciales, conservando el aviso de la licencia MIT.

## Jugar

Entra en **[virtuanista.github.io/parkour-template](https://virtuanista.github.io/parkour-template/)**. No hay que instalar nada.

Para empezar tu propio juego, pulsa **[Usar plantilla](https://github.com/virtuanista/parkour-template/generate)** o clona el repositorio (ver [Ejecutar en local](#ejecutar-en-local)).

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/capturas/menu.png" width="100%" alt="Pantalla de inicio"><br><sub>Pantalla de inicio</sub></td>
    <td width="50%" align="center"><img src="docs/capturas/wallrun.png" width="100%" alt="Wall run en la comparación A/B"><br><sub>Wall run en la comparación A/B</sub></td>
  </tr>
</table>

## Controles

| Acción | Teclado y ratón | Mando | Táctil |
| --- | --- | --- | --- |
| Moverse | WASD o flechas | Stick izquierdo | Arrastrar en la mitad izquierda |
| Cámara | Ratón (clic para capturar el puntero) | Stick derecho | Arrastrar en la mitad derecha |
| Esprintar | Mayús | RT o pulsar el stick izquierdo | Arrastrar más lejos |
| Saltar, vault, mantle | Espacio | A | Botón *Saltar* |
| Agacharse y deslizar | C o Ctrl | B | Botón *Agachar* |
| Repetir el recorrido | R | | |
| Volver al menú | Tab | | |

## Características

| Mecánica | Cómo se activa | Cómo funciona |
| --- | --- | --- |
| Carrera y sprint | WASD, Mayús | Aceleración y fricción configurables |
| Salto | Espacio | Margen al salir del borde (coyote time) y pulsación anticipada (buffer) |
| Vault | Espacio, o automático en B | Obstáculos de 0,45 a 1,25 m y hasta 1,1 m de fondo |
| Mantle | Espacio, o automático en B | Plataformas de hasta 2 m con sitio para ponerse de pie |
| Cornisa | Saltar hacia ella | Agarre, desplazamiento lateral, trepar o soltarse |
| Wall run | Saltar junto a un muro a más de 4 m/s | Hasta 1,3 s con gravedad reducida |
| Wall jump | Espacio en la pared | Impulso hacia fuera |
| Deslizar | C a más de 4,3 m/s | Cuerpo bajo; no se levanta si hay techo |
| Voltereta | Caer rápido en movimiento | Conserva la velocidad; sin ella, caída dura |
| Reaparición | Caer al vacío | Vuelve al último punto de control |

- **Dos variantes de control**: A, manual, y B, fluida. Reparto 50/50, `?variant=A|B` para forzar una y `?mode=ab` para compararlas.
- **Cámara** con colisión, y controles de teclado, ratón, mando y táctil.

## Cómo funciona

- **Simulación determinista** a 60 Hz, separada del render.
- **Detección del entorno** por trazas: altura, fondo, espacio libre y suelo de salida.
- **Animación procedural** con IK de dos huesos: las manos buscan el borde real.
- **Pruebas** unitarias, A/B con 200 recorridos simulados por variante y E2E en Chrome, con CI y despliegue en GitHub Pages.

| Quieres cambiar | Archivo |
| --- | --- |
| Velocidades, alturas y tiempos | `src/core/config.ts` |
| El nivel | `src/core/level.ts` |
| Estados y movimientos | `src/core/character.ts` |
| Personaje y animación | `src/view/rig.ts` |
| Luces, colores y cámara | `src/view/stage.ts` |
| Menú e interfaz | `index.html`, `src/style.css` |

**Límites:** colisiones con cajas rectas, sin rampas ni mallas; sin multijugador. El A/B usa bots, así que no sustituye a jugadores reales. El mando y el táctil aún no se han probado en dispositivos físicos.

## Ejecutar en local

Hace falta [Node.js](https://nodejs.org) 24 (la versión que usan la CI y el despliegue).

```sh
git clone https://github.com/virtuanista/parkour-template.git
cd parkour-template
npm install
npm run dev
```

| Comando | Para qué |
| --- | --- |
| `npm run check` | Tipos, build y todas las pruebas (las E2E usan Chrome) |
| `npm test` | Pruebas unitarias y A/B |
| `npm run ab` | Resultados A/B detallados |
| `npm run preview` | Ver el build en `localhost:4173` |

## Créditos y licencia

Código, nivel y arte originales bajo licencia [MIT](LICENSE), con mecánicas habituales del género. three.js (MIT) pertenece a sus autores. Sin código ni assets de otros juegos o motores.

---

<div align="center">

Hecho por [Pepe Alvar](https://github.com/virtuanista)

</div>
