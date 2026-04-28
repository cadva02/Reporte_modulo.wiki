
### 1. ¿Qué hace el usuario en la GUI?

En la ventana, el usuario presiona uno de estos botones:
- **Triangulo**
- **Cuadrado**
- **Circulo**

Cada botón llama a su función correspondiente:
- `TrianguloButton.clicked → _dibujar_triangulo()` 
- `CuadradoButton.clicked → _dibujar_cuadrado()` 
- `CirculoButton.clicked → _dibujar_circulo()` 

---

### 2. Preparación: pose de trabajo y parámetros del robot

Antes de trazar, el robot se mueve a una pose base definida como:

- `ROBOT_WORK = (x, y, z, roll, pitch, yaw)` (líns. 23–25)

El flujo típico en cada función de dibujo es:
1. Validar que el robot esté conectado (`self.arm != None`).
2. Mostrar estado: `"dibujando ..."`
3. Mover a `ROBOT_WORK` con `set_position(...)`
4. Generar una lista de puntos (X, Y) de la figura.
5. Recorrer esos puntos y ejecutar `set_position` para trazar.

---

### 3. Funciones

#### A) `VentanaControl._dibujar_cuadrado()`  

**Qué hace:**
- Toma como origen `(x0, y0)` la pose `ROBOT_WORK`.
- Define los vértices del cuadrado con lado `CUADRADO_LADO` (50 mm).
- Traza la figura recorriendo los puntos en orden y regresando al inicio.

**Trayectoria generada (en XY):**
- (x0, y0)
- (x0 + L, y0)
- (x0 + L, y0 + L)
- (x0, y0 + L)
- (x0, y0)

donde `L = CUADRADO_LADO`.

**Movimiento real:**
Cada punto se ejecuta con:
`self.arm.set_position(x=..., y=..., z=z0, roll=roll0, pitch=pitch0, yaw=yaw0, speed=20, wait=True)`

---

#### B) `VentanaControl._dibujar_circulo()`  

**Qué hace:**
- Usa `CIRCULO_DIAMETRO = 50 mm` → radio = 25 mm.
- Genera puntos sobre la circunferencia con trigonometría (cos/sin).
- Usa `pasos = 60`, es decir, 61 puntos contando el cierre (0 a 60).

**Generación de puntos:**
Para cada paso:
- `angulo = (i * 360/pasos) en radianes`
- `x = x0 + radio*cos(angulo)`
- `y = y0 + radio*sin(angulo)`

Luego recorre la lista y envía `set_position` para cada punto.

> Nota: un mayor número de pasos da un círculo más “suave”, pero aumenta el tiempo de ejecución.

---

#### C) `VentanaControl._dibujar_triangulo()`  

**Qué hace:**
- Dibuja un triángulo equilátero con `TRIANGULO_LADO = 50 mm`.
- Calcula su altura: `altura = lado * sqrt(3)/2`.
- Define 3 vértices y regresa al inicial.

**Puntos usados (en XY):**
- (x0, y0)  → vértice de inicio
- (x0 + lado/2, y0 - altura/2)
- (x0 - lado/2, y0 - altura/2)
- (x0, y0)  → cierre

Luego recorre esos puntos con `set_position`.

---
