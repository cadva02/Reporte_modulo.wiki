# Dibujo bidimensional usando G-code (Inkscape) + xArm Python SDK (Lite 6)

Este documento explica el flujo completo para **generar un archivo G-code** a partir del contorno de una imagen usando **Inkscape**, y luego **ejecutar ese G-code** en un plano X–Y con un robot **xArm Lite 6** mediante **xArm-Python-SDK**.  
Además, incluye el **diseño de experimento**, mostrando **cómo se comunica y controla el Lite 6** para dibujar sobre papel.

---

## 1) Diseño de experimento (comunicación y control del Lite 6)

Esta sección describe **la forma en la que se comunica y se controla el xArm Lite 6** durante la generación de imágenes en papel.

### 1.1 Objetivo del experimento
- Convertir una imagen en una trayectoria 2D (G-code).
- Ejecutar esa trayectoria con el Lite 6 sobre una hoja de papel.
- Evaluar: precisión del trazo, continuidad, necesidad de pausas para cambio de color y compensaciones en Z.

> Comentario personal: el “reto real” no es sólo mover X–Y, sino lograr un **contacto consistente** entre pluma y papel. En la práctica, pequeñas diferencias de altura o inclinación cambian muchísimo el resultado visual del trazo.

### 1.2 Comunicación con el Lite 6
La comunicación se realiza desde un PC (Python) hacia el robot usando **xArm-Python-SDK**, siguiendo este flujo:

1. **Conexión al robot** usando su IP mediante `XArmAPI(ip)`.
2. **Habilitar movimiento** con `motion_enable(True)`.
3. Definir un **modo de operación** con `set_mode(0)`.
4. Colocar al robot en estado listo con `set_state(0)`.
5. Ejecutar una secuencia de comandos `set_position(...)` para trazar el dibujo.

> Comentario personal: yo considero que llevar a home del sistema puede ser un error porque al cambiar a un robot distinto, puede tiener problemas o que el home habilitado se encuentre del otro lado del dibujo, por lo que este puede variar demasiado.

### 1.3 Control del movimiento (cómo se “dibuja”)
En el experimento, cada punto del G-code se traduce a un punto del espacio del robot:

- **Lectura del G-code**: se toman líneas que contienen coordenadas `X` e `Y`.
- **Parseo**: usando regex para extraer valores numéricos.
- **Escalado y traslado**:
  - `scaled_x`, `scaled_y` convierten el espacio de la imagen/G-code al espacio físico del robot.
  - `start_x`, `start_y` funcionan como el **origen sobre el papel**.
- **Control en Z**:
  - `target_z` define qué tanto “baja” la herramienta para trazar.
  - Se usan ajustes por rangos de `yy` para compensar zonas donde el trazo puede quedar más alto o más bajo.

> Comentario personal: esta corrección por rangos en `yy` es una solución práctica cuando el plano no es perfecto. Idealmente se haría una calibración del plano (nivelación o malla), además, no recomiendo apretar totalmente el lapiz al soporte, ya que una ligera inclinacion de roll pitch o yaw, lo puede tronar o lastimar el papel. Recomiendo una pequeña guía si se utilizan lapices de colores. Si utilizamos plumones, recomiendo sí apretarlo, pero colocar el z a ras, para que las pequeñas variaciones no lastimen su punta.

### 1.4 Pausas por trayectoria (cambio de color)
Se detecta un marcador textual en el G-code (`"End cutting path"`) y se agrega una pausa para interacción:

- Al finalizar una trayectoria:
  - Se detiene el avance lógico del programa.
  - Se solicita al usuario cambiar pluma/color.
  - Se reanuda con la tecla `'r'`.

> Comentario personal: esta pausa manual hace el proceso más lento, pero lo vuelve controlable y repetible. Además, al parar en cada path, es fácil suponer el color siguiente a utilizar, ya que para justo donde iniciará el nuevo trazo.

### 1.5 Variables críticas del experimento (recomendación)
- `speed`: velocidad de trazado.
- `altura` y `target_z`: presión/altura efectiva.
- `scale_x`, `scale_y`, `start_x`, `start_y`: calibración geométrica.
- Condición del papel: fijación, movimiento.
- Herramienta: tipo de pluma, punta, fricción.

---

## 2) Requisitos

### Software
- Inkscape (para vectorizar la imagen y exportar trayectorias)
- Extensión / generador de G-code en Inkscape (según tu instalación)
- Python 3.x
- Librería **xArm-Python-SDK**

### Hardware (referencia)
- Robot **xArm Lite 6**
- Herramienta de “dibujo” (pluma/lápiz)
- Superficie de trabajo (hoja/papel) 

---

## 3) Generación de G-code desde una imagen en Inkscape

### 3.1 Importar imagen
1. Abre Inkscape y crea un documento nuevo.
2. Importa la imagen desde una ruta local.

### 3.2 Vectorizar contorno (bitmap → vector)
1. Ve al menú **Trace** y selecciona **Bit map vectorization**.
2. En el menú emergente selecciona:
   - **Detection mode**: *Border detection* (detección de bordes)

> Resultado esperado: obtendrás una trayectoria vectorial (contorno) a partir de la imagen.

### 3.3 Ajustar tamaño de página al dibujo
1. Ve a **Archive → Document properties**
2. Ajusta la página para que coincida con las dimensiones de la imagen/vector.

### 3.4 Definir herramienta (Tool definition)
1. Ve a **Extensions → Gcode generator → Library tools**
2. Usa la configuración predefinida si aplica.
3. Define el diámetro de herramienta (si aplica a tu extensión), por ejemplo:
   - **Tool diameter: 5 mm**

### 3.5 Definir origen (Orientation points)
1. Ve a **Extensions → Gcode generator → Orientation points**
2. Selecciona **Two points mode** para fijar el origen de referencia 2D.

### 3.6 Exportar trayectoria G-code (Gcode path)
1. Ve a **Extensions → Gcode generator → Gcode path**
2. Define:
   - Nombre del archivo de salida
   - Ruta donde se guardará el `.ngc`

---

## 4) Ejecución del G-code con Python + xArm-Python-SDK

Para usar correctamente la librería y acceder a complementos, trabaja dentro de:

`xArm-Python-SDK/example/wrapper/common`

### 4.2 Inicialización del robot (ejemplo)
```python
import os
import sys
import time
import re

sys.path.append(os.path.join(os.path.dirname(__file__), '../../..'))

from xarm.wrapper import XArmAPI

arm = XArmAPI(ip)
arm.motion_enable(enable=True)
arm.set_mode(0)
arm.set_state(state=0)

```

### 4.3 Contar líneas del archivo G-code (opcional)
```python
ngc_file = 'spidermannew_0001.ngc'
with open(ngc_file, 'r') as fp:
    total_lines = sum(1 for line in fp)
print(f'Total Number of lines: {total_lines}')
```

### 4.4 Parseo de coordenadas X/Y y movimiento del robot (con pausa por trayectoria)
Python puede extraer coordenadas con `re` (regex) desde las líneas del G-code.  
En este proyecto, además se detecta el final de cada trayectoria (*path*) para **pausar** y permitir el **cambio de color/pluma**:

```python
with open(ngc_file) as gcode:
    for line in gcode:
        line = line.strip()
        
        if "End cutting path" in line:
            if current_path < total_paths:
                print("\n[PAUSA] Fin de trayectoria detectado.")
                
                wait_key = ""
                while wait_key.lower() != 'r':
                    wait_key = input(">>> Trayectoria terminada. Cambia el color/pluma y presiona 'r' para continuar: ")
                
                print("Siguiente trayectoria iniciada...")
            current_path += 1
            skip_mode = (current_path == total_paths)
            continue
        
        if not skip_mode:
            coord = re.findall(r'[XY][+-]?\d+\.\d+', line)
            if len(coord) >= 2:
                xx = re.findall(r'[+-]?\d+\.\d+', coord[0])[0]
                yy = re.findall(r'[+-]?\d+\.\d+', coord[1])[0]
                
                scaled_x = (float(xx) - min_x) * scale_x - scale_range / 2 + start_x
                scaled_y = (float(yy) - min_y) * scale_y - scale_range / 2 + start_y
                target_x = scaled_x
                target_y = scaled_y

                if float(yy) > 150:
                    target_z = 31 - altura
                elif 50 < float(yy) <= 150:
                    target_z = 31 - altura - 1
                else:
                    target_z = 31 - altura - 2
                
                arm.set_position(
                    x=target_x, y=target_y, z=target_z,
                    roll=180, pitch=0, yaw=0,
                    speed=20, wait=True
                )
```

#### Notas importantes
- El valor de `z` fija la altura de trabajo (presión/Contacto con el papel).
- La no uniformidad del espacio real (papel, inclinación, herramienta) puede requerir casos especiales (pequeños offsets o correcciones por zonas).

---

## 5) Troubleshooting / Problemas comunes

- **El dibujo sale desplazado**: ajusta `start_x` / `start_y` y escalas (`scale_x`, `scale_y`).
- **La herramienta no toca el papel**: ajusta `altura` o el cálculo de `target_z`.
- **Trazo muy “marcado” o rompe el papel**: sube `target_z` (menos presión) o reduce fricción/cambia pluma.
- **G-code con comandos no contemplados**: filtra líneas no relevantes o extiende el parseo.
- **Trazo tembloroso o muy lento**: ajusta `speed` y evita `wait=True` en cada punto si tu estrategia permite agrupar movimientos.

---

## 6) Archivos sugeridos en el repositorio

- `gcode/` → archivos `.ngc` generados (ej. `spidermannew_0001.ngc`)
- `scripts/` → Python para ejecutar el G-code (ej. `demogcode.py`)
- `images/` → imágenes originales
- `docs/` → documentación extra (calibración, fotos del montaje, resultados)

---

## 7) Referencias
- Inkscape: vectorización y extensiones
- xArm-Python-SDK: ejemplos y wrapper de control del robot