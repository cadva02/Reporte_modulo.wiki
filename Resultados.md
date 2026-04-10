En esta sección se presentan los resultados de la generación de una imagen en papel usando el **xArm Lite 6** con **tres colores diferentes**, incluyendo el procedimiento/código utilizado, la **imagen final** y un **video** con la ejecución completa del programa.

### 1. ¿Cómo se generó la imagen en 3 colores?

La estrategia utilizada fue dividir el dibujo en **tres trayectorias (paths)** independientes y ejecutar cada trayectoria con un color distinto.  
El cambio de color se realizó **manualmente**: al detectar el final de un path dentro del archivo G-code (marcado como `"End cutting path"`), el programa **pausa**, solicita al usuario cambiar la pluma (o color) y continúa al confirmar con la tecla `'r'`.

**Flujo aplicado:**
1. Generar el G-code desde Inkscape (trayectorias separadas).
2. Ejecutar el script Python que:
   - Lee el `.ngc`
   - Detecta el final de cada trayectoria
   - Pausa para cambio de color
   - Continúa con la siguiente trayectoria
3. Repetir hasta completar el total de trayectorias (3 colores).

> Comentario: La pausa es buena, el problema es colocar a la altura exacta de nuevo el nuevo lapiz, creo lo ideal sería recalibrarlo tras cada path, el problema de esto es que haría el proceso mucho más lento.

---

### 2. Código/procedimiento usado para el cambio de color (pausas por path)

El siguiente fragmento muestra la lógica base empleada: cuando se detecta `"End cutting path"`, se detiene el flujo hasta que el usuario cambie la pluma y presione `'r'`.

```python
if "End cutting path" in line:
    if current_path < total_paths:
        print("\n[PAUSA] Fin de trayectoria detectado.")

        wait_key = ""
        while wait_key.lower() != 'r':
            wait_key = input(
                ">>> Trayectoria terminada. Cambia el color/pluma y presiona 'r' para continuar: "
            )

        print("Siguiente trayectoria iniciada...")

    current_path += 1
    skip_mode = (current_path == total_paths)
    continue
```

**Elección de colores:** 
- Path 1 → Negro
- Path 2 → Rojo
- Path 3 → Azul

---

### 3. Evidencia: video de ejecución por color (3 colores)

Video ejecución color azul:
[azul](https://youtu.be/vEuFt05xygw9)

Video ejecución color rojo:
[rojo](https://youtu.be/TbqFj4jsl_o)

Video ejecución negro:
[negro](https://youtu.be/D9VEYo19luE)

---

### 4. Evidencia: resultado final

![completo](https://github.com/user-attachments/assets/1cdd9898-7cde-445f-a401-cd306e753418)

---

### 5. Capturas sugeridas (para que quede “completo” el reporte)
- Foto del montaje (papel, sujeción, pluma, robot)
- Foto del resultado final completo (3 colores)
- Foto detalle (para ver continuidad del trazo)
- Video continuo (sin cortes) mostrando los 3 cambios de color