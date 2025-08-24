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