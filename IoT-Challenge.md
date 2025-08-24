Welcome to the Challenge-IoT wiki!
# Sistema IoT para Detección de Deslizamientos

**Integrantes:**  
- Daniel Pareja Franco  
- Juan José Forero Peña  
- Josué Sarmiento  

**Asignatura:** Internet de las Cosas  
**Universidad de La Sabana**  
**Fecha:** 25 de agosto de 2025  

---

## **1. Introducción**
Este proyecto desarrolla un **sistema IoT** capaz de detectar **señales tempranas de inestabilidad en taludes** mediante el monitoreo en tiempo real de variables críticas:  
- **Inclinación del talud**  
- **Intensidad de lluvia**  
- **Vibración**  
- **Humedad del suelo**  

La lógica de fusión combina al menos **tres señales** para activar **notificaciones locales (in situ)** sin depender de una red de comunicaciones externa.

---

## **2. Contextualización**
En mayo de **2025**, las fuertes lluvias en las regiones de **Tabio** y **Cajicá** (Cundinamarca) provocaron deslizamientos de tierra que afectaron viviendas, cerraron vías y dejaron a más de **2.200 familias damnificadas**.  

El monitoreo temprano de variables como inclinación, vibración y humedad es clave para prevenir tragedias y tomar decisiones oportunas. Este proyecto propone un sistema IoT con **detección, análisis y alerta local**, accesible y escalable, diseñado para operar incluso en zonas sin conectividad.

---

## **3. Resumen del Proyecto**
**Objetivo general:**  
Diseñar e implementar un sistema IoT de **detección de inestabilidad de taludes** que:  
- Mida **inclinación**, **intensidad de lluvia**, **vibración** y **humedad del suelo**.  
- Utilice **fusión lógica de señales** para generar una alerta válida.  
- Emita una **notificación inmediata** mediante indicadores sonoros y visuales **sin conexión a internet**.

---

## **4. Solución Propuesta**

### **4.1 Restricciones de diseño**
- **Técnicas:** uso de ESP32, sensores I2C/analógicos, sin Raspberry Pi.  
- **Económicas:** presupuesto aproximado de **$171,000 COP**.  
- **Espacio:** prototipo portable y compacto.  
- **Escalabilidad:** capacidad de integrar más sensores o comunicación inalámbrica en futuras versiones.  
- **Temporales:** entrega funcional el 25 de agosto de 2025.

---

### **4.2 Arquitectura del sistema**
#### **Diagrama de bloques**
*(Agregar imagen con arquitectura hardware/software)*

**Componentes principales:**
- **Microcontrolador:** ESP32 DevKit V1.  
- **Sensores:** MPU6050, YL-83, SW-420, Soil Moisture v1.2.  
- **Actuadores:** Buzzer activo, LEDs RGB, pantalla LCD u OLED.  
- **Alimentación:** Batería LiPo + módulo de carga y opción de respaldo solar.  

---

### **4.3 Lógica de Fusión**
**Niveles de alerta:**
| Nivel | Estado       | Condición |
|--------|-------------|-----------|
| 0      | Verde       | Sin señales críticas |
| 1      | Amarillo    | 1 señal crítica |
| 2      | Amarillo+   | 2 señales críticas |
| 3      | Rojo        | ≥3 señales críticas |
| 4      | Crítico     | Riesgo inminente |

**Condición de alerta roja:**
```
IF (inclinación > umbral_crítico) AND
(lluvia > umbral_intenso) AND
(vibración detectada OR humedad > saturación)
THEN alerta_roja = TRUE
```

---

### **4.4 Diagramas UML**
*(Agregar diagramas para el flujo principal y módulos de software, usando draw.io o Lucidchart)*

---

## **5. Configuración Experimental**
- **Simulador:** [Wokwi](https://wokwi.com) para pruebas iniciales.  
- **Entorno físico:** pruebas controladas en laboratorio.  
- **Variables probadas:** inclinación, vibración, humedad y lluvia.  
- **Procedimiento:** medición continua con intervalos de actualización de **100 ms**.  
- **Calibración:** ajuste de umbrales mediante pruebas repetidas y registro de datos en el monitor serial.

---

## **6. Resultados y Análisis**
- **Pruebas de funcionamiento exitosas** en simulación y hardware real.  
- **Alertas precisas** cuando se superan umbrales críticos.  
- Visualización en tiempo real de variables en el LCD.  
*(Agregar capturas de pantalla o gráficas de validación)*

---

## **7. Autoevaluación**
- **Fortalezas:**  
  - Sistema modular y escalable.  
  - Alertas inmediatas y confiables.  
  - Código bien documentado.  
- **Debilidades:**  
  - Sensores analógicos sensibles a ruido.  
  - Dependencia de calibración manual inicial.  

---

## **8. Conclusiones y Trabajo Futuro**
- **Conclusiones:**  
  - Se logró un sistema funcional de detección temprana con lógica de fusión confiable.  
  - La implementación cumple los requerimientos de alerta local sin dependencia de redes.  

- **Trabajo Futuro:**  
  - Incorporar comunicación LoRa o NB-IoT para alertas remotas.  
  - Integrar panel solar más robusto para autonomía extendida.  
  - Implementar almacenamiento de datos y analítica en la nube.

---

## **9. Referencias**
- [1] El Tiempo. (2025). *Lluvias en Cundinamarca provocan graves deslizamientos en vía Tabio-Cajicá*.  
- [2] El Espectador. (2025). *Más de 50 familias afectadas por deslizamientos y lluvias torrenciales en Cajicá*.  
- [3] Gobernación de Cundinamarca. (2025). *Cundinamarca declara calamidad pública por intensas lluvias*.  
- [4] Sisgeo. (s.f.). *Deslizamientos y riesgos naturales*.  
- [5] Vestalia. (2022). *Qué es un talud y para qué sirve*.

---

## **10. Anexos**

### **10.1 Código Fuente**
**Versión para Wokwi:**  
`/code/simulacion_wokwi.ino`

**Versión ESP-IDF (producción):**  
`/code/main.c`

---

### **10.2 Esquemáticos**
*(Agregar aquí diagramas de conexión generados en Fritzing o KiCad)*

---

### **10.3 Presupuesto Detallado**
| Categoría               | Costo (COP) |
|-------------------------|-------------|
| Sensores principales    | $41,000     |
| Sistema de alertas      | $35,000     |
| Alimentación            | $70,000     |
| Componentes electrónicos| $25,000     |
| **Total**               | **$171,000** |

---

### **10.4 Video**
[![Video de validación](link_del_video)](link_del_video)

*(Duración máxima: 5 minutos. Incluir demostración del prototipo en acción.)*

---

## **11. Estructura de Repositorio**

📂 Proyecto-IoT-Deslizamientos
┣ 📂 code
┃ ┣ simulacion_wokwi.ino
┃ ┣ main.c
┣ 📂 docs
┃ ┣ diagramas/
┃ ┣ fotos/
┃ ┗ pruebas/
┣ 📂 extras
┃ ┗ datasheets/
┣ README.md
┗ LICENSE

---

