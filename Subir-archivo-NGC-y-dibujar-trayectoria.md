
### X.1 ¿Qué hace el usuario en la GUI?

1. Presiona el botón **Subir**.
2. Selecciona un archivo con extensión **`.ngc`** desde el explorador de archivos del sistema.
3. (Opcional) Verifica en la caja de texto que se cargó el archivo.
4. Presiona **Dibujar** para que el robot ejecute la trayectoria.

---

### X.2 Archivos involucrados

#### A) `control_movimientos.py`
- Función principal de “Subir”:
  - `VentanaControl._seleccionar_archivo()`

Esta función abre un diálogo nativo del sistema y coloca el nombre del archivo en `archivo_texto` (QLineEdit).

#### B) `dibujar_ngc.py`
- Función principal para dibujar:
  - `dibujar_archivo_ngc(controlador, robot_work)`

Esta función lee el archivo NGC seleccionado y ejecuta movimientos del robot siguiendo las coordenadas X/Y.

---

### X.3 Función de seleccionar archivo

#### `VentanaControl._seleccionar_archivo()`
**Responsabilidad:** permitir al usuario seleccionar un archivo `.ngc` desde el sistema operativo.

**Cómo funciona:**
- Abre un diálogo con:
  - Título: `"Seleccionar archivo NGC"`
  - Carpeta inicial: `Path.home()`
  - Filtro: `"Archivos NGC (*.ngc)"`

**Fragmento clave:**
- `QtWidgets.QFileDialog.getOpenFileName(...)`

**Salida/efecto:**
- Si el usuario selecciona un archivo, la función:
  - obtiene el nombre `Path(archivo).name`
  - lo muestra en la caja de texto: `self.ui.archivo_texto.setText(nombre_archivo)`

---

### X.4 Función de dibujar trayectoria NGC

#### `dibujar_archivo_ngc(controlador, robot_work)` (en `dibujar_ngc.py`)
**Responsabilidad:** leer el archivo `.ngc` seleccionado y convertir sus líneas en movimientos del robot.

**Validaciones iniciales:**
1. Si `controlador._archivo_ngc is None` → error: *no hay archivo seleccionado*
2. Si `controlador.arm is None` → modo local (no mueve robot)

**Ejecución general:**
1. Mueve el robot a la pose base `robot_work` (para iniciar desde un origen conocido).
2. Abre el archivo y recorre línea por línea.
3. Busca coordenadas con regex:
   - patrón: `r'[XY]-?\d+\.?\d*'`
4. Al detectar la primera coordenada válida, la usa como `origen_archivo`.
5. Para las siguientes líneas, calcula desplazamientos relativos:
   - `dx = xx - origen_archivo[0]`
   - `dy = yy - origen_archivo[1]`
6. Traduce a coordenadas del robot:
   - `target_x = x0 + dx`
   - `target_y = y0 + dy`
7. Envía el movimiento con:
   - `arm.set_position(x=target_x, y=target_y, z=z0, ..., speed=100, wait=True)`

**Al finalizar:**
- Regresa el robot a `ROBOT_WORK`.
- Limpia `controlador._archivo_ngc` y el `archivo_texto` de la GUI.

---
