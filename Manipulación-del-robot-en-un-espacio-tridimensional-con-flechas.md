
## 1. Arquitectura de Control
La implementación de la lógica de movimiento se distribuye en dos módulos especializados que separan la lógica de cálculo de la gestión de la interfaz:

* **`movimientos.py`**: Define el núcleo matemático y los modelos de datos para la actualización de coordenadas 2D en el plano cartesiano.
* **`control_movimientos.py`**: Actúa como el orquestador del sistema, gestionando la ventana principal, la captura de eventos de periféricos y la comunicación con los controladores del robot.

---

## 2. Modelado de Datos y Lógica de Desplazamiento
El sistema utiliza una estructura de datos inmutable para garantizar la integridad de las coordenadas durante el ciclo de ejecución.

### A. Gestión de Posición
Se emplea una `dataclass` denominada `Posicion(x, y)` que representa el estado actual del efector final en el plano. Al ser inmutable, cada movimiento genera una nueva instancia de estado, evitando efectos secundarios en el rastro de coordenadas.

### B. Patrón de Ejecución de Movimientos
Cada dirección de movimiento está encapsulada en clases específicas (`Arriba`, `Abajo`, `Izquierda`, `Derecha`), las cuales implementan un método `ejecutar(posicion)`. Esto permite definir incrementos fijos y reglas de validación para cada eje de forma independiente.

---

## 3. Interfaz de Usuario y Flujo de Eventos (Qt)
El panel de **Movimiento** permite la interacción directa mediante botones direccionales. Para ofrecer una experiencia de control fluida, el sistema utiliza un esquema de eventos basado en el estado del botón (`pressed` / `released`).

### A. Movimiento Continuo y Repetición Automática
Para evitar desplazamientos erráticos y permitir un control intuitivo, se han implementado dos temporizadores (timers) que gestionan la repetición de pasos:

1. **`_hold_delay` (300 ms):** Un retardo inicial que distingue entre una pulsación corta (un solo paso) y una pulsación prolongada.
2. **`_hold_timer` (100 ms):** Una vez superado el retardo inicial, este timer ejecuta el movimiento de forma cíclica mientras el botón permanezca presionado.

### B. Sincronización GUI-Hardware
Cada pulsación activa una respuesta dual:
1. **Actualización Lógica:** Se refresca el indicador visual en la GUI para mostrar la posición teórica actual.
2. **Desplazamiento Físico:** Se envía un comando de actualización al robot real, traduciendo la dirección en un desplazamiento cartesiano proporcional en los motores.

---

## 4. Resumen de Componentes de Control

| Componente | Responsabilidad Técnica |
| :--- | :--- |
| **`_conectar_botones()`** | Vincula los eventos de Qt con las rutinas de movimiento continuo. |
| **`_ejecutar()`** | Actualiza la instancia de `Posicion` y refresca la vista del usuario. |
| **`_mover_robot()`** | Traduce la dirección lógica a comandos de bajo nivel para el hardware. |
| **`_conectar_robot(ip)`** | Establece el protocolo de comunicación y prepara el robot para la recepción de datos. |

---

## 5. Diagrama de Flujo de Operación
Al presionar una flecha de dirección, el flujo sigue la siguiente secuencia:

1.  **Evento `pressed`:** Activa `_iniciar_movimiento_continuo`. Se ejecuta el primer paso inmediatamente.
2.  **Validación de Tiempo:** Si el tiempo de presión supera los 300ms, se activa la repetición cada 100ms.
3.  **Inferencia y Movimiento:** El sistema consulta el estado en `movimientos.py` y envía la señal al actuador.
4.  **Evento `released`:** Ejecuta `_detener_movimiento_continuo`, deteniendo todos los timers y estabilizando la posición final del robot.

---