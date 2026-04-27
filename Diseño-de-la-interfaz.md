Para facilitar la interacción con el robot y agrupar las actividades del módulo, se desarrolló una interfaz gráfica en Python usando Qt5 (PyQt5). Esta GUI actúa como una “capa” de control que permite ejecutar las siguientes 4 acciones principales:

1. **Manipulación del robot en un espacio tridimensional** mediante flechas (movimiento incremental) o por coordenadas.  
   - Si se usa control por coordenadas, se debe evaluar una trayectoria libre de colisiones con el mismo robot.

2. **Dibujo sobre una hoja de papel** de una figura geométrica básica (una de las siguientes):
   - Cuadrado de **5 cm** de lado  
   - Triángulo equilátero de **5 cm** de lado  
   - Círculo de **5 cm** de diámetro

3. **Dibujo de un patrón a partir de código G**:  
   - El usuario selecciona/entrega un archivo con la trayectoria y el robot realiza el trazo correspondiente.

4. **Reconocimiento de figuras con cámara**:  
   - El usuario imprime en una hoja un **cuadrado, un círculo y un triángulo**.
   - El robot debe posicionarse sobre las figuras en la secuencia: **triángulo → cuadrado → círculo**, incluso si cambia la ubicación en una prueba distinta.


---

### 1. Vista general de la interfaz

La interfaz fue construida en **Qt Designer** y posteriormente conectada al código Python. La ventana principal integra:

- **Panel “Movimiento” (manual):** botones tipo flechas para mover el efector final en incrementos controlados.
- **Panel “Archivos”:** selección/carga de archivos (por ejemplo `.ngc`) y botón para ejecutar el trazo.
- **Panel de visualización/estado:** muestra posición actual, estado de conexión e IP del robot.
- **Botones de figuras:** accesos directos para dibujar **Triángulo, Cuadrado y Círculo**.
- **Modo de operación:** botones **Manual** y **Auto** para alternar el control.

<img width="1600" height="900" alt="qt5" src="https://github.com/user-attachments/assets/caa0e268-c1e9-4bd9-8b2c-6ee4ca265de1" />

---

### 2. Componentes principales (mapeo GUI → función)

#### A) Control de movimiento (flechas)
- Propósito: mover el robot en pequeños incrementos (+X, -X, +Y, -Y).

#### D) Dibujo de figuras
- Propósito: generar trayectorias internas desde la GUI (sin G-code).
- Implementación: al presionar **Triángulo/Cuadrado/Círculo**, el programa calcula puntos sobre el plano y los envía con `set_position`.
- Parámetros clave:
  - escala 5 cm
  - punto de inicio 

#### C) Dibujo por archivo G-code
- Propósito: cargar un archivo `.ngc` desde la GUI y ejecutar la trayectoria.
- Flujo:
  1) **Subir** archivo  
  2) Mostrar ruta/selección en la sección “Archivos”  
  3) Ejecutar con **Dibujar**  

#### E) Reconocimiento por cámara (secuencia fija)
- Propósito: detectar **triángulo, cuadrado y círculo** en una hoja, aunque cambien de posición.
- Comportamiento requerido: posicionarse en el orden:
  1) Triángulo  
  2) Cuadrado  
  3) Círculo
- Resultado esperado: el robot calcula los centros/puntos objetivo y se mueve a cada uno en ese orden.

<img width="792" height="640" alt="movimientos" src="https://github.com/user-attachments/assets/2782c2ff-6e96-4140-9f33-a98a4657506e" />
---
