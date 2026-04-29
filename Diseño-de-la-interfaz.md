

Este documento describe la integración final del ecosistema robótico, el cual es gestionado a través de una interfaz gráfica (GUI) desarrollada en **Python** utilizando el framework **PyQt5**. La GUI actúa como el centro neurálgico que coordina la visión artificial, la interpretación de código G y el control cinemático del brazo robótico.

---

## 1. Vista General de la Interfaz
La interfaz fue construida mediante **Qt Designer** y conectada a la lógica de Python para ofrecer una "capa" de control intuitiva. La ventana principal unifica todas las capacidades del módulo en un solo entorno operativo.

![qt5](https://github.com/user-attachments/assets/caa0e268-c1e9-4bd9-8b2c-6ee4ca265de1)

### Paneles Principales:
* **Panel “Movimiento” (Manual):** Control direccional mediante botones para mover el efector final en incrementos controlados.
* **Panel “Archivos”:** Gestión de carga de archivos de trayectoria (`.ngc`) y control de ejecución de dibujo.
* **Panel de Visualización/Estado:** Monitorización en tiempo real de la posición actual, estado de conexión e IP del robot.
* **Botones de Figuras:** Accesos directos para la ejecución de rutinas de dibujo automáticas (Triángulo, Cuadrado y Círculo).

---

## 2. Componentes Principales y Mapeo de Funciones

El sistema está diseñado para ejecutar cuatro acciones pilares, vinculando cada elemento visual de la GUI con funciones específicas en el backend:

### A. Control de Movimiento (Manipulación 2D/3D)
Permite mover el robot en pequeños incrementos (+X, -X, +Y, -Y). Al utilizar el control por coordenadas, el sistema evalúa internamente una trayectoria segura para evitar colisiones con la propia estructura del hardware.

### B. Dibujo de Figuras Geométricas
Genera trayectorias internas de forma inmediata sin necesidad de archivos externos. Al presionar los botones dedicados, el programa calcula los puntos sobre el plano y los envía mediante comandos `set_position`.
* **Escala:** Figuras estandarizadas a **5 cm (50 mm)**.
* **Figuras soportadas:** Cuadrado, Triángulo Equilátero y Círculo.

### C. Dibujo por Archivo G-Code (NGC)
Permite la ejecución de trazos complejos diseñados en software externo.
1.  **Subir:** El usuario selecciona el archivo desde el explorador.
2.  **Validar:** Se muestra la ruta del archivo en la sección "Archivos".
3.  **Ejecutar:** El botón "Dibujar" inicia la interpretación línea por línea del código G.

---

## 3. Reconocimiento por Cámara y Secuenciación Autónoma
Esta funcionalidad integra el modelo de visión YOLO para interactuar dinámicamente con objetos físicos en una hoja de papel.

* **Detección:** El sistema identifica la posición de un cuadrado, un círculo y un triángulo simultáneamente.
* **Comportamiento de Secuencia Fija:** El robot está programado para posicionarse sobre las figuras siguiendo un orden estricto:
    1.  **Triángulo**
    2.  **Cuadrado**
    3.  **Círculo**
* **Inteligencia Espacial:** El robot calcula los centros de cada figura y actualiza su objetivo incluso si la ubicación de las figuras cambia en distintas pruebas.

---

## 4. Resumen de Mapeo GUI → Función

| Elemento GUI | Acción Realizada | Parámetro Clave |
| :--- | :--- | :--- |
| **Botones Flecha** | Movimiento Manual | Incremento en mm |
| **Botones Figuras** | Trayectoria Matemática | Lado/Diámetro 50mm |
| **Botón Subir** | `_seleccionar_archivo()` | Filtro `.ngc` |
| **Modo Auto/Manual** | Cambio de Estado | Prioridad de Control |

![movimientos](https://github.com/user-attachments/assets/2782c2ff-6e96-4140-9f33-a98a4657506e)

---

Este ecosistema garantiza una operación versátil, permitiendo al usuario transitar desde un control manual minucioso hasta una autonomía completa basada en visión artificial y trayectorias preprogramadas.