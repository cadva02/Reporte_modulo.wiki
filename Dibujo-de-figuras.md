
### 1. Cómo se implementa

Su estructura es la siguiente:

- **`dibujar_figuras.py`**  
  Contiene las funciones:
  - `dibujar_cuadrado(controlador, robot_work, lado)`
  - `dibujar_circulo(controlador, robot_work, diametro)`
  - `dibujar_triangulo(controlador, robot_work, lado)`

La GUI principal (ventana y control manual) está en:

- **`control_movimientos.py`**  
  Contiene:
  - clase `VentanaControl` (interfaz, conexión de botones, conexión al robot)

---

### 2. Flujo del sistema (GUI → función → robot)

1. El usuario presiona un botón en la GUI:
   - **Triangulo**
   - **Cuadrado**
   - **Circulo**

2. `control_movimientos.py` recibe el evento `.clicked` y llama a la función correspondiente de `dibujar_figuras.py`.

3. `dibujar_figuras.py`:
   - valida que `controlador.arm` exista (robot conectado)
   - mueve a la pose base `robot_work`
   - genera una lista de puntos XY (trayectoria)
   - recorre la trayectoria enviando `arm.set_position(...)`

---

### 3. Funciones

> Archivo: `dibujar_figuras.py`

#### A) `dibujar_cuadrado(controlador, robot_work, lado)`
- **Entrada:**
  - `controlador`: normalmente una instancia de `VentanaControl`
  - `robot_work`: tupla `(x0, y0, z0, roll0, pitch0, yaw0)`
  - `lado`: tamaño del lado en mm (para 5 cm → **50 mm**)
- **Trayectoria (puntos XY):**
  1. `(x0, y0)`
  2. `(x0 + lado, y0)`
  3. `(x0 + lado, y0 + lado)`
  4. `(x0, y0 + lado)`
  5. `(x0, y0)` (cierre)
- **Salida:** trazo del cuadrado en el papel, manteniendo `z0` constante.

#### B) `dibujar_circulo(controlador, robot_work, diametro)`
- **Entrada:**
  - `diametro`: diámetro en mm (para 5 cm → **50 mm**)
- **Trayectoria:**
  - radio = `diametro / 2`
  - se generan `pasos = 60` puntos alrededor de 360°
  - para cada punto:
    - `x = x0 + radio*cos(angulo)`
    - `y = y0 + radio*sin(angulo)`
- **Salida:** trazo aproximado del círculo (mientras más pasos, más suave).

#### C) `dibujar_triangulo(controlador, robot_work, lado)`
- **Entrada:**
  - `lado`: lado en mm (para 5 cm → **50 mm**)
- **Cálculo:**
  - `altura = lado * sqrt(3) / 2`
- **Trayectoria (puntos XY):**
  1. `(x0, y0)`
  2. `(x0 + lado/2, y0 - altura/2)`
  3. `(x0 - lado/2, y0 - altura/2)`
  4. `(x0, y0)` (cierre)
- **Salida:** triángulo equilátero en el papel.

---