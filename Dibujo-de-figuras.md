
## 1. Arquitectura de Implementación
La lógica de dibujo se desacopla de la interfaz de usuario para permitir una mayor escalabilidad y facilitar el mantenimiento de las funciones matemáticas:

* **`dibujar_figuras.py`**: Biblioteca de funciones especializadas que contienen las ecuaciones cinemáticas para generar las trayectorias de cada figura.
* **`control_movimientos.py`**: Gestiona la interacción del usuario mediante la clase `VentanaControl`, actuando como el disparador de los eventos de dibujo.

---

## 2. Flujo de Control (GUI → Trayectoria → Hardware)
El proceso de ejecución sigue una cadena de responsabilidad bien definida para garantizar la seguridad del hardware:

1.  **Activación de Evento:** El usuario selecciona una figura (Triángulo, Cuadrado o Círculo) en la GUI.
2.  **Validación de Conexión:** El sistema verifica que el objeto `controlador.arm` esté instanciado y comunicado con el robot físico.
3.  **Establecimiento de Pose Base:** El robot se desplaza a la coordenada de referencia `robot_work` $(x_0, y_0, z_0)$, que define el punto de inicio en el papel.
4.  **Generación de Puntos:** Se calcula una lista de coordenadas $XY$ basada en la geometría seleccionada.
5.  **Ejecución Cinemática:** El controlador recorre la lista enviando comandos `set_position(...)` de forma secuencial, manteniendo la altura $z$ constante para asegurar un trazo uniforme.

---

## 3. Algoritmos de Trayectoria

### A. Geometría Cuadrangular
La función `dibujar_cuadrado` genera un camino cerrado basado en cuatro vértices principales.
* **Cálculo:** Dado un punto de origen $(x_0, y_0)$ y un lado $L$, el sistema recorre los puntos $(x_0, y_0) \rightarrow (x_0+L, y_0) \rightarrow (x_0+L, y_0+L) \rightarrow (x_0, y_0+L)$ regresando al origen.
* **Precisión:** Ideal para calibrar la ortogonalidad de los ejes del robot.

### B. Geometría Circular (Aproximación por Pasos)
La función `dibujar_circulo` utiliza funciones trigonométricas para descomponer el movimiento circular en segmentos lineales mínimos.
* **Algoritmo:** Se dividen los $360^\circ$ en **60 pasos** de discretización.
* **Ecuación:** Para cada paso $\theta$, se calcula:
  $$x = x_0 + r \cdot \cos(\theta)$$
  $$y = y_0 + r \cdot \sin(\theta)$$
* **Resultado:** Un trazo fluido que emula un arco continuo mediante una alta densidad de puntos.

### C. Geometría Triangular (Equilátero)
La función `dibujar_triangulo` calcula los vértices de un triángulo equilátero centrando la figura respecto al origen.
* **Cálculo de Altura:** Se utiliza la constante geométrica $h = L \cdot \frac{\sqrt{3}}{2}$.
* **Trayectoria:** Los puntos se distribuyen simétricamente para mantener el equilibrio visual de la figura respecto al punto de inicio.

---

## 4. Resumen de Parámetros Técnicos

| Figura | Parámetro de Entrada | Unidades | Tipo de Trayectoria |
| :--- | :--- | :--- | :--- |
| **Cuadrado** | Lado ($L$) | mm | Lineal (4 puntos) |
| **Círculo** | Diámetro ($D$) | mm | Circular (60 puntos) |
| **Triángulo** | Lado ($L$) | mm | Lineal (3 puntos) |

---
