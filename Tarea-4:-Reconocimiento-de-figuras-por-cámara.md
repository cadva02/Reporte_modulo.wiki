
## 1. Arquitectura del Software
La implementación se articula en dos módulos principales que operan de manera coordinada:

* **`vision_detection.py`**: Responsable de la gestión de la cámara, la conexión con el motor de inferencia y el procesamiento de imágenes.
* **`control_movimientos.py`**: Administra la interfaz gráfica de usuario (GUI) y traduce las detecciones en comandos de movimiento (control manual, dibujo de figuras y rutinas de elevación).

---

## 2. Captura de Video (DroidCam)
Para la adquisición de imágenes se utiliza la clase `DroidCamConfig`, que establece un flujo de video IP. Esta configuración permite utilizar un dispositivo móvil como cámara inalámbrica, facilitando la alineación del plano de trabajo sin las limitaciones físicas de una webcam fija.

* **Endpoint:** `http://10.50.120.60:4747/video`
* **Protocolo:** Se integra mediante `cv2.VideoCapture` de OpenCV, permitiendo un procesamiento de frames eficiente dentro del flujo de la aplicación.

---

## 3. Inferencia de IA con YOLO y Roboflow
El núcleo de la inteligencia visual es un modelo **YOLO (You Only Look Once)**, entrenado y desplegado a través de la plataforma **Roboflow**. El sistema se encuentra actualmente en operación y es capaz de clasificar y localizar objetos en tiempo real con alta fidelidad.

* **Modelo:** Identificado como `shapeclassifier_group_9_id_409/1`.
* **Funcionamiento:** El `VisionDetectionController` envía frames al modelo mediante la librería `inference`. Este devuelve una estructura de datos con:
    * **Clase:** Tipo de figura detectada (triángulo, cuadrado, círculo, etc.).
    * **Confianza:** Porcentaje de certeza de la detección.
    * **Bounding Box:** Coordenadas espaciales de la figura dentro del cuadro de imagen.
* **Visualización:** Se utilizan las herramientas de `supervision` para dibujar anotaciones (cajas y etiquetas) sobre el video en vivo mostrado en la GUI.

---

## 4. Posicionamiento y Ejecución de Trayectorias
El componente crítico del sistema es la capacidad de transformar los datos de la imagen en acciones físicas. Este proceso de posicionamiento ya está integrado y funcional:

### A. Transformación de Coordenadas
El sistema toma el centroide $(x, y)$ detectado por YOLO en el espacio de la imagen (píxeles) y lo mapea al espacio de trabajo del robot (milímetros). Esto se logra mediante una matriz de transformación que considera la resolución de la cámara y la escala real del plano.

### B. Alineación del Plano de Trabajo
Debido a la versatilidad de la DroidCam, se garantiza que la cámara mantenga una vista cenital (superior) paralela a la superficie. Esto minimiza errores de perspectiva y asegura que las coordenadas obtenidas por la visión coincidan con el alcance físico de los actuadores del robot.

### C. Generación de Movimiento
Una vez confirmada la posición de la figura, el módulo `control_movimientos.py` toma el control para:
1.  Posicionar el efector final sobre el objetivo.
2.  Ejecutar la rutina de dibujo siguiendo el contorno detectado.
3.  Realizar acciones de manipulación como "subir" o mover piezas según la lógica del usuario.

---

## 5. Resumen de Funciones del Controlador de Visión

| Método | Descripción Técnica |
| :--- | :--- |
| **`start()`** | Inicializa la captura de video y arranca el timer de actualización (30ms). |
| **`_update_frame()`** | Lee el frame, ejecuta la inferencia YOLO, anota resultados y refresca la GUI. |
| **`_load_model()`** | Realiza el handshake con la API de Roboflow para cargar los pesos del modelo. |
| **`stop() / close()`** | Detiene los procesos, libera el puerto de la cámara y limpia la interfaz. |

---
