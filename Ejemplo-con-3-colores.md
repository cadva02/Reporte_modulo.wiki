# Example 1: Dibujo bidimensional usando G-code (Inkscape) + xArm Python SDK

Este documento explica el flujo completo para **generar un archivo G-code** a partir del contorno de una imagen usando **Inkscape**, y luego **ejecutar ese G-code** en un plano X–Y con un robot (xArm) mediante **xArm-Python-SDK**.

---

## 1) Requisitos

### Software
- Inkscape (para vectorizar la imagen y exportar trayectorias)
- Extensión / generador de G-code en Inkscape (según tu instalación)
- Python 3.x
- Librería **xArm-Python-SDK**

### Hardware (referencia)
- Robot xArm
- Herramienta de “dibujo” (por ejemplo, lápiz)
- Superficie de trabajo (hoja/papel) con un marco de referencia definido

---

## 2) Generación de G-code desde una imagen en Inkscape

### 2.1 Importar imagen
1. Abre Inkscape y crea un documento nuevo.
2. Importa la imagen desde una ruta local.

### 2.2 Vectorizar contorno (bitmap → vector)
1. Ve al menú **Trace** y selecciona **Bit map vectorization**.
2. En el menú emergente selecciona:
   - **Detection mode**: *Border detection* (detección de bordes)

> Resultado esperado: obtendrás una trayectoria vectorial (contorno) a partir de la imagen.

### 2.3 Ajustar tamaño de página al dibujo
1. Ve a **Archive → Document properties**
2. Ajusta la página para que coincida con las dimensiones de la imagen/vector.

### 2.4 Definir herramienta (Tool definition)
1. Ve a **Extensions → Gcode generator → Library tools**
2. Usa la configuración predefinida si aplica.
3. Define el diámetro de herramienta, por ejemplo:
   - **Tool diameter: 5 mm**

### 2.5 Definir origen (Orientation points)
1. Ve a **Extensions → Gcode generator → Orientation points**
2. Selecciona **Two points mode** para fijar el origen de referencia 2D

### 2.6 Exportar trayectoria G-code (Gcode path)
1. Ve a **Extensions → Gcode generator → Gcode path**
2. Define:
   - Nombre del archivo de salida
   - Ruta donde se guardará el `.ngc`
---

## 3) Ejecución del G-code con Python + xArm-Python-SDK

### 3.1 Recomendación de ubicación del script
Para usar correctamente la librería y acceder a complementos, trabaja dentro de una ruta como:

`xArm-Python-SDK/example/wrapper/common`

### 3.2 Inicialización del robot (ejemplo)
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

arm.move_gohome(wait=True)
```

### 3.3 Contar líneas del archivo G-code (opcional)
Esto sirve para tener una idea del tamaño del programa:

```python
ngc_file = 'spidermannew_0001.ngc'
with open(ngc_file, 'r') as fp:
    total_lines = sum(1 for line in fp)
print(f'Total Number of lines: {total_lines}')
```

### 3.4 Parseo de coordenadas X/Y y movimiento del robot
Python puede extraer coordenadas con `re` (regex) desde las líneas del G-code, además, en la próxima sección se para al terminar cada path para que se pueda colocar el nuevo color en el trazo:

```python
with open(ngc_file) as gcode:
    for line in gcode:
        line = line.strip()
        
        if "End cutting path" in line:
            if current_path < total_paths:
                print("\n[PAUSA] Fin de trayectoria detectado.")
                
                # Esperar interacción del usuario
                wait_key = ""
                while wait_key.lower() != 'r':
                    wait_key = input(">>> Trayectoria terminada. Cambia el color/pluma y presiona 'r' para continuar: ")
                
                print("Siguiente trayectoria iniciada...")
            current_path += 1
            skip_mode = (current_path == total_paths)
            continue # Saltar a la siguiente línea del archivo
        
        if not skip_mode:
            coord = re.findall(r'[XY][+-]?\d+\.\d+', line)
            if len(coord) >= 2: # Aseguramos que existan al menos X e Y
                # Extraer valores numéricos
                xx = re.findall(r'[+-]?\d+\.\d+', coord[0])[0]
                yy = re.findall(r'[+-]?\d+\.\d+', coord[1])[0]
                
                # Lógica de dibujo según altura definida previamente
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
                
                arm.set_position(x=target_x, y=target_y, z=target_z, roll=180, pitch=0, yaw=0, speed=20, wait=True)
```

#### Notas importantes
- El valor de `z` fija la altura de trabajo (ej. para apoyar el lápiz).
- La no uniformidad del espacio de trabajo puede requerir casos especiales (levantado/bajado de herramienta, saltos, cambios de velocidad, etc.).

---

## 4) Troubleshooting / Problemas comunes

- **El dibujo sale desplazado**: ajusta offsets X/Y según tu origen real.
- **La herramienta no toca el papel**: ajusta `z`.
- **G-code con comandos no contemplados**: filtra líneas no relevantes o extiende el parseo.
- **Trazo tembloroso o muy lento**: ajusta `speed`, `wait`.
---

## 6) Archivos sugeridos en el repositorio

- `gcode/` → archivos `.ngc` generados (ej. `spidermannew_0001.ngc`)
- `scripts/` → Python para ejecutar el G-code (ej. `demogcode.py`)

---

## 7) Referencias
- Inkscape: vectorización y extensiones
- xArm-Python-SDK: ejemplos y wrapper de control del robot