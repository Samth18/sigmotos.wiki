# Acta de Constitución del Proyecto SIG-Motos

## Descripción Completa del Proyecto

**Sistema Inteligente de Gestión para Talleres de Motos (SIG-Motos)** es una solución tecnológica integral diseñada para digitalizar y optimizar los procesos operativos de **empresas medianas y grandes de talleres de motocicletas** en Colombia. Este sistema minimiza el tiempo de registro de vehículos y errores humanos mediante automatización del ingreso vía visión artificial, gestión inteligente de inventarios, trazabilidad completa de mantenimientos y control optimizado de órdenes de trabajo.

El proyecto integra tecnologías **IoT (ESP32-CAM)**, **visión artificial (OCR para placas)**, **microservicios backend** y **interfaz web responsive**, permitiendo reducir tiempos de atención en un **40%** y generar reportes automatizados.

Desarrollado bajo **metodología XP con pruebas unitarias y CI/CD** durante el **periodo académico 2026-1 de la Universidad del Valle**.

**Objetivo principal:**
Convertir procesos manuales en flujos automatizados para empresas medianas y grandes.

**Público objetivo:**
Empresas medianas y grandes de talleres de motos enfocadas en minimizar tiempo de registro y errores humanos.

---

# Caso de Estudio

## 1. Datos Generales

| Campo                   | Detalle                                                           |
| ----------------------- | ----------------------------------------------------------------- |
| **Nombre del proyecto** | Sistema Inteligente de Gestión para Talleres de Motos (SIG-Motos) |
| **Patrocinador**        | Secretaría General Nacional de Proyectos - SGNP                   |
| **Dueño del proyecto**  | Profesor/Tutor Académico (Por definir)                            |
| **Líder del equipo**    | Samuel Escobar Rivera (2266363)                                   |
| **Cliente**             | Empresas medianas y grandes de Talleres de Motocicletas           |
| **Responsable técnico** | Equipo de desarrollo Universidad del Valle                        |
| **Fecha de inicio**     | Marzo 2026                                                        |
| **Fecha finalización**  | Junio 2026 (Periodo académico 2026-1)                             |
| **Fecha del acta**      | 14 de marzo de 2026                                               |
| **Lugar**               | Cali, Valle del Cauca, Colombia                                   |

### Integrantes del Equipo de Desarrollo

| Nombre                            | Código  |
| --------------------------------- | ------- |
| Juan David Pérez Valencia         | 2266289 |
| Joseph David Herrera Libreros     | 2266309 |
| Juan David Cuellar López          | 2266087 |
| César David Peñaranda Melo        | 2266265 |
| Jhonatan Andrés Diosa Garzón      | 2259535 |
| **Samuel Escobar Rivera (Líder)** | 2266363 |

---

## 2. Definición del Problema

Empresas medianas y grandes de talleres de motocicletas enfrentan **ineficiencias en el registro de ingreso de vehículos**, falta de **trazabilidad de mantenimientos** y **procesos manuales propensos a errores humanos**.

La desconexión entre la llegada del vehículo y la gestión digital de los datos **retrasa la atención al cliente y dificulta el control de inventarios y servicios realizados**.

---

## 3. Objetivos y Criterios de Éxito

| Objetivo                                                    | Criterios de evaluación            |
| ----------------------------------------------------------- | ---------------------------------- |
| Automatizar ingreso de vehículos mediante visión artificial | Tasa de éxito OCR > 95%            |
| Sistema de gestión de historial y servicios                 | Tiempo de consulta < 2s            |
| Calidad técnica del software (XP)                           | Cobertura de pruebas > 85% + CI/CD |

---

## 4. Alcance del Proyecto

### Dentro del Alcance (Periodo 2026-1)

* Firmware **ESP32-CAM** con OCR para registro automatizado
* Interfaz **web responsive**
* Automatización de flujos de mantenimiento
* Backend basado en **microservicios y APIs REST**

### Fuera del Alcance

* Reparación física de motocicletas
* Venta de repuestos
* Integración con ERP externos
* Aplicación móvil nativa
* Soporte hardware motocicletas

---

## 5. Suposiciones

* Wi-Fi constante en talleres medianos/grandes
* Usuarios con conocimientos básicos de uso web
* Servidores capaces de soportar concurrencia
* Placas legibles para OCR (>95%)

---

## 6. Restricciones

| Restricción | Detalle                            |
| ----------- | ---------------------------------- |
| Duración    | 4 meses (Periodo académico 2026-1) |
| Presupuesto | Recursos universitarios / SGNP     |
| Cronograma  | Alineado al calendario académico   |
| Tecnología  | Microservicios + seguridad         |

---

## 7. Riesgos Principales

| Riesgo                | Impacto                    | Probabilidad | Dueño          | Mitigación         |
| --------------------- | -------------------------- | ------------ | -------------- | ------------------ |
| Retraso académico     | Incumplimiento del periodo | Alta         | Samuel Escobar | Hitos semanales    |
| Fallo Wi-Fi           | Retraso IoT                | Media        | Joseph Herrera | Testing local      |
| Sobrecarga del equipo | Baja calidad de código     | Media        | Juan Pérez     | Rotación de tareas |

---

## 8. Matriz de Identificación de Riesgos

| #  | Categoría  | Riesgo                                 | Impacto Cuantificable      | Señal Temprana                 |
| -- | ---------- | -------------------------------------- | -------------------------- | ------------------------------ |
| 1  | Técnicos   | Precisión del OCR en lectura de placas | +25% tiempo registro       | Alta tasa lecturas incorrectas |
| 2  | Técnicos   | Limitaciones hardware ESP32-CAM        | -15% a 20% eficacia        | Imágenes borrosas              |
| 3  | Técnicos   | Datos insuficientes entrenamiento OCR  | +20% desarrollo            | Baja precisión                 |
| 4  | Técnicos   | Latencia conexión IoT                  | Mayor tiempo respuesta     | Retrasos envío imágenes        |
| 5  | Técnicos   | Baja calidad captura                   | Errores identificación     | Imágenes borrosas              |
| 6  | Técnicos   | Concurrencia base datos                | Fallos experiencia usuario | Registros duplicados           |
| 7  | Operativos | Falta pruebas carga                    | Cuellos de botella         | Timeout >10 peticiones         |
| 8  | Operativos | Diferencia entorno real                | Baja adopción              | Feedback negativo              |
| 9  | Operativos | Edge cases inventario                  | Descuadre stock            | Stock negativo                 |
| 10 | Operativos | Interfaz compleja                      | Errores de registro        | Soporte frecuente              |
| 11 | Operativos | Lentitud interfaz                      | Retrasos atención          | Carga lenta                    |
| 12 | Operativos | Compatibilidad navegadores             | Funciones no disponibles   | Errores visuales               |
| 13 | Externos   | Caída proveedor nube                   | Sistema inactivo           | Alertas proveedor              |
| 14 | Externos   | Cambio APIs                            | Desconfiguración           | Avisos depreciación            |
| 15 | Externos   | Ataque DDoS                            | Bloqueo tráfico            | Picos logs                     |
| 16 | Humanos    | Retraso académico                      | +25% tiempos entrega       | Pocos commits                  |
| 17 | Humanos    | Desbalance tareas                      | +30% errores               | Pendientes Trello              |
| 18 | Humanos    | Mala comunicación                      | -20% productividad         | Issues duplicados              |

---

# Descripción Detallada de los Riesgos

## Riesgos Técnicos

### 1. Precisión del OCR en la lectura de placas

Debido a condiciones ambientales como baja iluminación o suciedad en las placas, podría presentarse baja precisión en el reconocimiento OCR.

**Impacto:** incremento del 25% en el tiempo de registro.
**Señal temprana:** alta tasa de lecturas incorrectas.

### 2. Limitaciones de hardware ESP32-CAM

Las capacidades limitadas del dispositivo podrían reducir la eficacia del proceso de registro.

**Impacto:** reducción entre 15% y 20%.
**Señal temprana:** imágenes borrosas o procesamiento lento.

### 3. Datos insuficientes para entrenamiento

La falta de datos reales podría afectar el rendimiento del modelo OCR.

**Impacto:** aumento del tiempo de desarrollo en 20%.

### 4. Latencia en la conexión IoT

Dependencia de la conexión Wi-Fi para envío de imágenes.

**Impacto:** mayor tiempo de respuesta.

### 5. Baja calidad de captura

Limitaciones de cámara sin autoenfoque.

**Impacto:** registro manual adicional.

### 6. Problemas de concurrencia

Errores de integración entre OCR y base de datos.

**Impacto:** registros duplicados.

---

## Riesgos Operativos

### 7. Pruebas de carga insuficientes

El sistema podría colapsar bajo alta demanda.

### 8. Diferencia entre entorno real y pruebas

Interfaces no optimizadas para dispositivos móviles.

### 9. Edge cases de inventario

Escenarios no cubiertos en pruebas.

### 10. Interfaz compleja

Usuarios con poca experiencia tecnológica.

### 11. Lentitud en interfaz

Demasiadas consultas al backend.

### 12. Compatibilidad con navegadores

Errores en navegadores antiguos.

---

## Riesgos Externos

### 13. Caída del proveedor de nube

Indisponibilidad total del sistema.

### 14. Cambios en APIs externas

Reprogramación necesaria.

### 15. Ataques DDoS

Bloqueo del tráfico legítimo.

---

## Riesgos Humanos

### 16. Retraso por compromisos académicos

Impacto en tiempos de entrega.

### 17. Desbalance de carga laboral

Errores de desarrollo.

### 18. Problemas de comunicación

Duplicación de tareas.

---

## 9. Interesados

1. Empresas medianas y grandes de talleres
2. Mecánicos y usuarios finales
3. Profesor/Tutor del proyecto
4. Universidad del Valle
5. SGNP (patrocinador)
6. Proveedores IoT
7. Autoridades de tránsito
8. Clientes de talleres
9. Proveedores de repuestos
10. Comunidad GitHub

---

## 10. Hitos Principales

| Hito               | Fecha      | Responsable     |
| ------------------ | ---------- | --------------- |
| Prototipo OCR      | 15/04/2026 | Joseph Herrera  |
| Beta web           | 15/05/2026 | Juan Cuellar    |
| Pruebas integrales | 01/06/2026 | César Peñaranda |
| Entrega final      | 30/06/2026 | Samuel Escobar  |

---

# Aprobaciones

---

**Dueño del Proyecto (Profesor/Tutor)**
Fecha: ____ / ____ / 2026

Samuel Escobar Rivera (2266363)
**Líder del Equipo de Desarrollo**
Fecha: ____ / ____ / 2026

---

Nota: Acta oficial del proyecto **SIG-Motos — Periodo académico 2026-1**
Versión 1.3 — 14 marzo 2026
