# Eliminación del modo de vida infinita

## Objetivo

Retirar por completo el modo de vida infinita que se añadió para pruebas. En una
partida normal todo daño válido debe reducir la vida, sin interruptores de UI,
atajos de teclado ni API internas capaces de bloquearlo.

## Alcance

### Estado y daño

- `GameState` deja de declarar `infinite_health`,
  `infinite_health_changed`, `set_infinite_health()` y
  `toggle_infinite_health()`.
- `damage_halves()` conserva todas sus reglas actuales salvo la salida temprana
  por vida infinita.
- `reset_run()` ya no reinicia un flag que deja de existir.
- La vida inicial, vida máxima, salvavidas, curación y muerte no cambian.

### Interfaz y controles

- El mapa corporal de `TAB` deja de mostrar el botón `TestMode`.
- `BodyPanel` deja de conectar, actualizar o exponer el interruptor.
- `MapOverlay` deja de procesar la acción `test_mode`.
- Se elimina la acción `test_mode` de `project.godot`; la tecla `V` queda libre.
- Navegación, consumo de partes y apertura/cierre de `TAB` permanecen intactos.

### Documentación

Se actualizan `docs/agents/ESTADO_ACTUAL.md`, `docs/agents/REFERENCIA.md` y
`docs/ARQUITECTURA.md`. Los planes y especificaciones históricos que describen
la creación del modo se conservan como registro y no se reescriben.

## Estrategia TDD

Antes de modificar producción:

1. `run_lifecycle_tests.gd` exigirá que `GameState` no exponga propiedad ni API
   de vida infinita y comprobará que el daño reduce la vida.
2. `body_panel_tests.gd` exigirá que no exista `TestMode` ni el método de toggle.
3. `map_overlay_tests.gd` exigirá que `test_mode` no exista en `InputMap` y
   conservará las pruebas de navegación y consumo.

Estas pruebas deben fallar contra el estado actual. Después se aplica la
eliminación mínima y se ejecutan nuevamente, junto con `combat_smoke.tscn` y un
arranque controlado de Godot 4.7.1 sin errores.

## Criterios de aceptación

- No quedan referencias vigentes a `infinite_health`, `toggle_infinite_health`,
  `TestMode` ni a la acción `test_mode`, excepto en documentos históricos.
- Recibir daño reduce HP y llegar a cero conserva el ciclo normal de muerte.
- `TAB`, selección de partes, consumo y overlays continúan funcionando.
- Las suites afectadas y combate terminan sin fallos.
- El proyecto arranca con `errors: []` y `finalErrors: []`.

## Fuera de alcance

- Cambiar cantidades de daño, vida inicial o vida máxima.
- Alterar invulnerabilidad temporal de DASH u otras mecánicas legítimas.
- Añadir un reemplazo oculto o condicionado a builds de desarrollo.
