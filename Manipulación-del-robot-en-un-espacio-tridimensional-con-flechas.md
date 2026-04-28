
La implementación se concentra en:
- `control_movimientos.py` (ventana, eventos y lógica)
- `movimientos.py` (clases de movimiento y actualización de posición 2D)

---

### 1. ¿Qué hace el usuario en la interfaz?

En el panel **Movimiento**, el usuario presiona y suelta los botones:
- `B_arriba` (arriba)
- `B_abaj` (abajo)
- `B_Izq` (izquierda)
- `B_der` (derecha)

La GUI responde de dos formas:
1. **Actualiza un indicador lógico 2D** `Posicion(x, y)` (para mostrar en pantalla).
2. **Mueve el robot real** (si está conectado) actualizando el objetivo cartesiano X/Y, con un incremento fijo.

---

### 2. Archivos y clases involucradas

#### `movimientos.py`
- `Posicion`: dataclass inmutable con `x` y `y` (enteros).
- Movimientos (patrón simple por clases):
  - `Arriba.ejecutar(posicion) -> Posicion`
  - `Abajo.ejecutar(posicion) -> Posicion`
  - `Izquierda.ejecutar(posicion) -> Posicion`
  - `Derecha.ejecutar(posicion) -> Posicion`

Estas clases definen **cómo cambia el contador (x,y)** por cada pulsación.

#### `control_movimientos.py`
- `VentanaControl`: ventana principal, conecta botones y ejecuta la acción.
- `_conectar_botones()`: enlaza eventos Qt (pressed/released/clicked) con funciones.
- `_iniciar_movimiento_continuo(...)`: inicia movimiento al presionar.
- `_detener_movimiento_continuo()`: detiene el movimiento al soltar.
- `_ejecutar(...)`: actualiza posición, mueve robot y refresca la vista.
- `_mover_robot(nombre)`: convierte la dirección a un desplazamiento real en el robot.
- `_conectar_robot(ip)`: inicializa y deja el robot listo para moverse.

---

### 3. Flujo de eventos (Qt) para las flechas

La GUI usa `pressed` y `released` en cada flecha para permitir:
- **un movimiento inmediato** al presionar, y
- **repetición automática** si el usuario mantiene presionado el botón.

**Conexiones principales (resumen):**
- `B_arriba.pressed` → `_iniciar_movimiento_continuo("arriba", Arriba().ejecutar)`
- `B_arriba.released` → `_detener_movimiento_continuo()`

(igual para derecha, abajo e izquierda)

#### Repetición por mantener presionado
Se usan dos timers:

- `_hold_delay` (300 ms): espera antes de comenzar repetición.
- `_hold_timer` (cada 100 ms): ejecuta el movimiento mientras se mantenga presionado.

Esto evita que un toque corto repita múltiples pasos; solo repite si el botón se mantiene presionado.

---
