
## 1. Arquitectura de Implementación
El sistema de carga y ejecución se divide en una etapa de gestión de archivos en la interfaz y un motor de interpretación lógica:

* **`control_movimientos.py`**: Gestiona la interacción con el sistema de archivos del SO y la visualización del estado de carga en la GUI.
* **`dibujar_ngc.py`**: Contiene el motor de parsing (análisis) de G-Code que traduce las sentencias de texto en coordenadas cartesianas ejecutables por el hardware.

---

## 2. Flujo de Operación del Usuario
La ejecución de trayectorias externas sigue un proceso simplificado de cuatro pasos:

1.  **Selección:** El usuario activa el diálogo de búsqueda mediante el botón **Subir**.
2.  **Carga:** El sistema filtra y valida archivos con extensión `.ngc`, mostrando el nombre del archivo seleccionado en un `QLineEdit` para confirmar la lectura.
3.  **Ejecución:** Al presionar **Dibujar**, se dispara el hilo de procesamiento de trayectorias.
4.  **Finalización:** El robot retorna a su posición de reposo y la interfaz se limpia automáticamente para el siguiente proceso.

---

## 3. Lógica de Selección de Archivos
La función `_seleccionar_archivo()` implementa un diálogo nativo (`QFileDialog`) para asegurar una experiencia de usuario integrada con el sistema operativo.

* **Filtros de Seguridad:** Solo se permiten archivos con extensión específica para prevenir errores de interpretación.
* **Gestión de Rutas:** Utiliza la librería `pathlib` para manejar las rutas de archivos de forma agnóstica al sistema operativo (Windows/Linux), extrayendo únicamente el nombre relevante para la visualización en la interfaz.

---

## 4. Motor de Interpretación (Parsing) de Trayectorias
La función `dibujar_archivo_ngc` actúa como un intérprete que transforma el estándar G-Code en movimientos relativos para el brazo robótico.

### A. Algoritmo de Traducción de Coordenadas
Para asegurar que el dibujo se realice dentro del área de trabajo del robot, el sistema utiliza un esquema de **desplazamiento relativo**:
1.  **Punto de Referencia:** Se extrae la primera coordenada válida del archivo como `origen_archivo`.
2.  **Cálculo de Delta:** Para cada línea subsiguiente, se calcula la diferencia ($\Delta x, \Delta y$) respecto al origen del archivo.
3.  **Mapeo al Robot:** Se suma este delta a la posición base del robot (`robot_work`):
    $$Target_x = x_0 + (x_{ngc} - origen_x)$$
    $$Target_y = y_0 + (y_{ngc} - origen_y)$$

### B. Análisis por Expresiones Regulares (Regex)
El sistema emplea patrones de búsqueda avanzada (`r'[XY]-?\d+\.?\d*'`) para filtrar ruidos en el archivo (comentarios o comandos G no soportados) y extraer únicamente los valores numéricos de los ejes X e Y, garantizando la robustez del código ante archivos NGC con diferentes formatos de exportación.

---

## 5. Resumen de Componentes Técnicos

| Componente | Responsabilidad Técnica |
| :--- | :--- |
| **`QFileDialog`** | Provee la interfaz nativa para la selección del archivo. |
| **`re` (Regex)** | Extrae coordenadas específicas de líneas de texto complejas. |
| **`set_position`** | Envía la coordenada calculada al brazo con bloqueo (`wait=True`) para asegurar precisión. |
| **`ROBOT_WORK`** | Asegura que el robot comience y termine en una zona de seguridad. |

---
