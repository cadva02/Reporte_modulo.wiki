# Robots reconfigurables (MRR) y robots colaborativos (Cobots): alcances, usos y costos

Este documento resume **los alcances actuales**, **áreas de empleo** y, cuando es posible, **rangos de costo/precio** de:
1) **Robots Reconfigurables (MRR)**, y  
2) **Robots Colaborativos (Cobots)** en manufactura y ensamblaje.  

---

## 1) Robots Reconfigurables (MRR)

Los **MRR (Modular/Reconfigurable Robots)** son sistemas capaces de **cambiar su morfología** (forma/configuración) para adaptarse a distintas tareas o entornos. Se suelen clasificar en:

- **Intramódulo:** un solo robot cambia su forma (reconfiguración dentro de su propio cuerpo).
- **Intermódulo:** varios módulos se conectan/desconectan para formar diferentes configuraciones (ej. cadenas, redes, estructuras 3D).

### 1.1 Alcances actuales (estado del arte aplicado)
En la actualidad, sus principales alcances se observan más en **investigación y prototipos** que en uso industrial masivo:

- **Adaptabilidad morfológica:** pueden cambiar entre configuraciones según el terreno o tarea.  
  Ejemplo conceptual: pasar de “rueda” para desplazamiento en piso a “gusano” para tuberías o espacios angostos.
- **Versatilidad funcional:** con el mismo conjunto de módulos pueden realizar roles distintos (transporte, exploración, manipulación ligera) dependiendo de cómo se ensamblen.
- **Tolerancia a fallos (limitada/experimental):** en teoría, si un módulo falla, el sistema puede reconfigurarse para seguir funcionando. En la práctica, esto aún depende mucho del diseño y del nivel de autonomía del sistema.
- **Reconfiguración estructural:** pueden formar **estructuras 3D** (puentes, torres, soportes) o cambiar rigidez/forma para tareas específicas.

### 1.2 ¿Dónde se emplean hoy?
- **Exploración espacial:** se investigan estructuras desplegables y robots con alta adaptabilidad para entornos inciertos.
- **Búsqueda y rescate:** potencial para entrar en zonas confinadas y adaptarse a escombros, aunque gran parte sigue en prototipos.
- **Investigación académica y laboratorios:** es el uso más común (pruebas de algoritmos de reconfiguración, locomoción, control distribuido).
- **Manufactura modular (conceptual / prototipos):** ideas de celdas que cambian físicamente de configuración o herramienta, según el producto/lote.

### 1.3 Precio / costo
Muchos MRR (como ATRON o M-TRAN III) **no son productos comerciales**, por lo que **no existe un precio oficial**. Aun así, es común estimar costos por referencia:

#### a) Kits de investigación (referencia)
- **Kits modulares de investigación (ej. HEBI Robotics):** aprox. **$5,000 – $15,000 USD** por un brazo de 3–4 módulos (dependiendo de módulos, sensores y accesorios).

#### b) Proyectos académicos DIY (referencia)
- **Prototipos DIY:** desde **$15,000 MXN** (muy variable) usando impresión 3D y actuadores tipo Dynamixel u otros servos.

#### c) Estimación razonada (ejemplo: M-TRAN III)
El **M-TRAN III (Modular Transformer)** fue desarrollado por **AIST** y **Tokyo Tech** en Japón y se considera tecnología de laboratorio.  
Si existiera un producto con precisión similar, puede estimarse:

- **Por módulo individual (estimado):** **$2,500 – $4,500 USD** (aprox. **$42,500 – $76,500 MXN**)  
- **Sistema de 10 módulos (enjambre, estimado):** **$30,000 – $50,000 USD** (aprox. **$510,000 – $850,000 MXN**)

> Implicación práctica: por costo y dificultad de fabricación, es común validar primero en **simulación** (gemelo digital) con motores de física como **Gazebo** o **Webots**, antes de intentar construir un enjambre real.

---

## 2) Robots Colaborativos (Cobots)

Los **cobots** están diseñados para operar **cerca de humanos**, priorizando seguridad y facilidad de integración en líneas productivas. En manufactura y ensamble se usan por su flexibilidad, menor complejidad de instalación y estrategias de seguridad.

### 2.1 Alcances de los cobots en manufactura y ensamblaje
- **Seguridad para colaboración:** pueden operar con límites de fuerza/potencia y estrategias de detección/mitigación de contacto (alineado con prácticas de **ISO/TS 15066**).
- **Flexibilidad de despliegue:** más fáciles de reubicar entre estaciones (útil en producción de alto mix y cambios frecuentes).
- **Facilidad de programación:** soporte para enseñanza por demostración y herramientas de programación más accesibles.
- **Automatización de tareas repetitivas de ensamble:** atornillado, inserción, pick-and-place, empaque, carga/descarga de máquinas, inspección con visión.
- **Integración con visión y sensores:** inspección de calidad, guiado por cámara, corrección de posición de piezas.

### 2.2 Modos de operación (ISO 10218)
Los modos típicos de operación segura incluyen:
1. **Parada monitoreada con seguridad:** el robot se detiene cuando el humano entra a la zona.
2. **Guía manual (Hand Guiding):** el operador guía el brazo para enseñar trayectorias.
3. **Monitoreo de velocidad y separación (SSM):** el robot reduce velocidad conforme el humano se acerca.
4. **Limitación de potencia y fuerza (PFL):** el robot limita fuerza/potencia para reducir riesgo en caso de impacto.

---

## 3) Ejemplos de cobots: tipos, herramientas, precios y modos de operación

A continuación se listan ejemplos representativos, incluyendo **herramientas (EOAT)**, **modo de operación predominante** y **precio estimado**.

| Tipo de cobot | Ejemplo de modelo | Herramientas comunes (EOAT) | Modo de operación predominante | Precio estimado (USD) |
|---|---|---|---|---|
| Brazo articulado (6 DOF) | Universal Robots **UR5e** | Grippers eléctricos, atornilladores, visión, ventosas | **PFL** / SSM (según celda) | **$35,000 – $45,000** |
| Doble brazo (alta precisión) | ABB **YuMi (IRB 14000)** | Ventosas, pinzas de precisión, visión integrada | Ensamble fino + seguridad colaborativa | **$40,000 – $60,000** |
| Carga pesada | Fanuc **CRX-25iA** | Paletizado, soldadura (según configuración), grippers robustos | **PFL** (con validación) | **$45,000 – $55,000** |
| Económico / educación | Elephant Robotics **myCobot** | Mini grippers, ventosas pequeñas, marcadores | Educativo / prototipado | **$600 – $1,500** |

### 3.1 Herramientas (EOAT) más comunes en manufactura y ensamble
- **Grippers eléctricos:** agarre de piezas con control de fuerza y repetibilidad.
- **Grippers de vacío (ventosas):** ideal para empaques, superficies planas, pick-and-place.
- **Atornilladores eléctricos:** ensamble de componentes, control de torque.
- **Sistemas de visión (cámaras):** inspección de calidad, detección de pieza, corrección de pose.
- **Herramientas de soldadura / procesos:** según aplicación y validación de seguridad.

---

## Referencias 

- Fabbretti, R. (2026, March 10). *Son robots modulares reconfigurables, y tal vez algún día gobiernen el mundo*. Gizmodo En Español. https://es.gizmodo.com/son-robots-modulares-reconfigurables-y-tal-vez-algun-dia-gobiernen-el-mundo-2000225680

- Collaborative Robot Leasing. (n.d.). *Collaborative robot leasing*. Universal Robots. https://www.universal-robots.com/services/collaborative-robot-leasing/

- International Organization for Standardization. (n.d.). *ISO/TS 15066:2016(en), Robots and robotic devices — Collaborative robots*. ISO. https://www.iso.org/obp/ui/en/#iso:std:iso:ts:15066:ed-1:v1:en

- Elephant Robotics. (2023, January 3). *MyCobot*. Elephant Robotics. https://www.elephantrobotics.com/en/mycobot-en/

- InfoNegocios. (n.d.). *Crean robots capaces de reconfigurarse y adaptarse al entorno: desafían lo que se entiende por movilidad*. InfoNegocios Paraguay. https://infonegocios.com.py/infotecnologia/crean-robots-capaces-de-reconfigurarse-y-adaptarse-al-entorno-desafian-lo-que-se-entiende-por-movilidad