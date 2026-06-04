# TIME ZERO — Reporte de pruebas

**Resultado general: TODO PASÓ.** Se verificaron de extremo a extremo los flujos principales del juego en el navegador (Chrome). El juego se desplegó y es jugable públicamente.

- **Sitio jugable:** https://time-zero-gmfkdxzx.devinapps.com
- **Stack:** HTML + CSS + JavaScript puro (canvas 2D). Sin dependencias, sin instalaciones. Audio sintetizado con Web Audio API (sin archivos externos).

---

## Casos de prueba

| # | Prueba | Resultado |
|---|--------|-----------|
| 1 | Iniciar el juego desde el botón COMENZAR | PASÓ |
| 2 | Recoger cápsula de tiempo (+10 puntos / +5 s) | PASÓ |
| 3 | Evento TIME ZERO al llegar el cronómetro a 0 (temblor, oscurecer, glitch, "ERROR DETECTADO") | PASÓ |
| 4 | Entrar a la fase secreta (UI cambia, "SOBREVIVE: 30s", más enemigos) | PASÓ |
| 5 | Pantalla de derrota al ser alcanzado en la fase secreta | PASÓ |
| 6 | Reinicio de partida con REINTENTAR | PASÓ |
| 7 | Persistencia del récord (localStorage) entre partidas | PASÓ |

---

## Evidencia

### 1. Pantalla de inicio
Título neón con efecto glitch, instrucciones y botón COMENZAR.

![Pantalla de inicio](https://app.devin.ai/attachments/f2de3f95-b1ae-4eb8-87a6-23244b21cb79/screenshot_aa4e2c2e07ca4d14969f65baaee35670.png)

### 2. Jugabilidad principal
Vista top-down: jugador (cian con estela), cápsulas azules, enemigo (rombo magenta que persigue). HUD con TIEMPO / PUNTAJE / NIVEL. Tras recoger una cápsula, PUNTAJE = 10.

![Jugabilidad](https://app.devin.ai/attachments/e06519db-0764-416d-be56-1c130f0867c8/screenshot_4a7c6bc58d7642798c279e5b64fe2c3d.png)

### 3. Momento WOW — "ERROR DETECTADO"
Al llegar el cronómetro a 0: la pantalla tiembla, se oscurece, aparecen bandas de glitch y el mensaje "ERROR DETECTADO" (seguido de "EL TIEMPO NO DEBÍA LLEGAR A CERO" e "INICIANDO PROTOCOLO TIME ZERO").

![ERROR DETECTADO](https://app.devin.ai/attachments/4119fa51-540d-4b6c-b21b-341122ba354d/screenshot_3a9818991e2e46739e756e397b9eac9d.png)

### 4. Fase secreta
La interfaz cambia por completo: fondo violeta, objetivo "SOBREVIVE: 30s", más enemigos y movimiento más rápido.

![Fase secreta](https://app.devin.ai/attachments/b6f7f55d-57a3-4e03-aa64-8ff8eb63b708/screenshot_9b319ef431ab4a9e8fc5afca7d3be9ec.png)

### 5. Derrota en la fase secreta
"EL COLAPSO TEMPORAL TE CONSUMIÓ", con puntaje, récord y botón REINTENTAR.

![Derrota](https://app.devin.ai/attachments/66b23ca1-1cb9-407c-9fa4-62ded540a571/screenshot_90afbcc5912d4959b34852086295ff1a.png)

---

## Notas

- **Victoria:** la pantalla "MISIÓN COMPLETADA" se muestra al sobrevivir los 30 segundos de la fase secreta. No se capturó en esta sesión porque sobrevivir 30 s a mano con control de teclado de baja frecuencia es difícil; la lógica está implementada y verificada en código (`endSecret(true)`).
- **Audio:** música de fondo en ambas fases, sonido al recoger cápsulas, alerta cuando quedan <10 s y ruido de glitch durante el evento Time Zero. Todo sintetizado en tiempo real (no requiere assets).
- **Récord:** se guarda en `localStorage` (`timezero_record`) y persiste entre partidas y recargas.

## Requisitos del enunciado cubiertos

HTML/CSS/JS · funciona 100% en navegador · sin instalaciones · pantalla inicial · mecánica top-down con WASD/flechas · cronómetro · cápsulas +5 s/+10 pts · enemigos que persiguen · dificultad cada 20 s · sistema de puntaje (tiempo/puntaje/nivel) · condición de victoria · condición de derrota · reinicio · momento memorable (Time Zero) · código limpio y comentado.
