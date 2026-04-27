Para el desarrollo de la interfaz se utilizó **Qt Designer**, el cual genera un archivo de diseño con extensión **`.ui`** (formato XML).  
Posteriormente, este archivo se **traduce a Python** usando la herramienta `pyuic5`, generando un archivo **`.py`** (por ejemplo `Lite6.py`) que contiene la clase `Ui_MainWindow`.

En este repositorio se incluyen ambos archivos:
- `Lite6.ui` → diseño de la interfaz (Qt Designer)
- `Lite6.py` → código Python autogenerado por `pyuic5`

---

### 1. Flujo de trabajo 

1. **Diseñar la GUI en Qt Designer**
   - Crear/editar el archivo: `Lite6.ui`
   - Guardar cambios (botones, layouts, nombres de widgets, etc.)

2. **Convertir el `.ui` a `.py`**
   - Generar/actualizar el archivo Python (autogenerado) con `pyuic5`

3. **Conectar señales y lógica**
   - Importar `Lite6.py` desde un archivo “controlador” (por ejemplo `control_movimientos.py`)
   - En ese archivo escribir la lógica (handlers) para botones, lectura de archivos, envío de comandos al robot, etc.


---

### 2. Instalación rápida de herramientas (PyQt5)

En Linux (en un entorno virtual):
```bash
pip install PyQt5 PyQt5-tools
```

---

### 3. Comando para traducir `.ui` a `.py`

Ejecutar el siguiente comando en la carpeta donde está `Lite6.ui`:

```bash
pyuic5 -x Lite6.ui -o Lite6.py
```

**¿Qué hace esta línea?**
- `pyuic5`: compilador/conversor de interfaces de Qt a Python.
- `-x`: agrega un bloque `if __name__ == "__main__":` para poder ejecutar y visualizar la UI directamente (útil para prueba rápida).
- `Lite6.ui`: archivo de entrada.
- `-o Lite6.py`: archivo de salida generado.

---

### 4. Código de control

Como `Lite6.py` es autogenerado, la lógica (por ejemplo: qué pasa al presionar “Subir”, “Dibujar”, flechas, Triángulo/Cuadrado/Círculo, Manual/Auto) debe ir en un archivo aparte, el utilizado fue:

-  `movimientos.py` y `control_movimientos.py` , donde el primero se encarga de traducir y el segundo juntar la interfaz con todos los demás archivos para compilar las instrucciones

---
