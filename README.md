# Siberian Fighter

Juego de lucha 2D estilo arcade con nueve luchadores: Salo, Javierch, Plátano, Modes, Manu, Motes, Vic, Bocos y Joserra.

Modos:
- **1 JUGADOR**: combate suelto contra un rival al azar.
- **MODO ARCADE**: eliges luchador y vas venciendo a los otros ocho uno a uno; tras el cuarto aparece el jefe intermedio y al final el jefe final. Si pierdes, puedes continuar contra el mismo rival.

Jefes: están en `BOSSES` (index.html). El jefe final es **Comisario Misterio** (id `jefe`, sprites `img/jefe_*.webp`, grita «¡Siberia!» y lanza botellas de whisky; para la voz real, añade `snd/siberia.mp3`). El jefe intermedio es **El Preparao** (id `jefe2`, sprites `img/jefe2_*.webp`, lanza expedientes y grita «¡Barra libre!»; voz real opcional en `snd/barralibre.mp3`); para añadirlos, súbelos como un luchador más (`img/`, `META`, `CH`) y pon su id en `BOSSES`.

Jugar: https://naramsin24.github.io/Siberian/

En el iPhone: ábrelo en Safari → Compartir → Añadir a pantalla de inicio, y juega en horizontal.

- Controles: A D mover · W saltar · S agacharse · F puño · G patada · H especial (también ← → ↑ ↓ · K puño · L patada · Ñ especial)
- Bloquear: mantener la dirección contraria al rival · P pausa · M sonido
