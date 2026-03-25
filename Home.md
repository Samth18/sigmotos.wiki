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
## 7. Matriz de Identificación de Riesgos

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

## 8. Interesados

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

## 9.Especificación de Requisitos - SIG-Motos

Este documento detalla los requerimientos funcionales y no funcionales para el **Sistema Inteligente de Gestión para Talleres de Motos (SIG-Motos)**, alineados con los objetivos de automatización y eficiencia técnica del proyecto.

## 1. Requisitos Funcionales (RF)
Definen las funciones específicas que el sistema debe ser capaz de realizar.

### 1.1 Módulo IoT y Visión Artificial
* **RF-01: Captura de Imagen:** El sistema debe capturar automáticamente una imagen de la placa del vehículo mediante el módulo ESP32-CAM al detectar un ingreso.
* **RF-02: Procesamiento OCR:** El sistema debe extraer los caracteres alfanuméricos de la imagen de la placa utilizando algoritmos de reconocimiento óptico de caracteres.
* **RF-03: Consulta Automática de Historial:** Al identificar la placa, el sistema debe recuperar automáticamente el historial de mantenimientos y datos del propietario desde la base de datos.

### 1.2 Gestión de Operaciones (Web)
* **RF-04: Gestión de Órdenes de Trabajo:** El sistema debe permitir la creación, actualización y cierre de órdenes de servicio, vinculando mecánicos y tareas específicas.
* **RF-05: Control de Inventario Dinámico:** El sistema debe descontar de forma automática los repuestos y suministros del inventario global una vez que se registren en una orden de servicio.
* **RF-06: Registro de Clientes y Vehículos (CRM):** El sistema debe permitir el registro manual de nuevos clientes y motocicletas en caso de ser la primera visita al taller.
* **RF-07: Seguimiento de Estados:** El sistema debe permitir visualizar el estado actual de cada vehículo en el taller (Ej: En diagnóstico, En reparación, Listo para entrega).

### 1.3 Reportes y Analítica
* **RF-08: Generación de Reportes de Ingresos:** El sistema debe generar informes sobre la facturación diaria, semanal y mensual del taller.
* **RF-09: Alertas de Stock Crítico:** El sistema debe emitir notificaciones visuales cuando un producto del inventario alcance el nivel mínimo de existencias definido.

---

## 2. Requisitos No Funcionales (RNF)
Definen las restricciones y atributos de calidad que debe cumplir el sistema.

### 2.1 Eficiencia y Desempeño
* **RNF-01: Precisión del OCR:** El sistema debe garantizar una tasa de éxito en el reconocimiento de placas superior al **95%** en condiciones de iluminación adecuadas.
* **RNF-02: Tiempo de Respuesta:** La identificación de la placa y la carga de datos del vehículo en la interfaz web no debe superar los **2 segundos**.
* **RNF-03: Concurrencia:** El backend debe ser capaz de procesar al menos 10 peticiones simultáneas de actualización de estado sin degradación del servicio.

### 2.2 Calidad Técnica y Desarrollo
* **RNF-04: Cobertura de Código:** Siguiendo la metodología XP, el proyecto debe mantener una cobertura de pruebas unitarias mínima del **85%**.
* **RNF-05: Arquitectura de Microservicios:** El sistema debe estar desacoplado en microservicios para permitir escalabilidad independiente de los módulos (OCR, Inventario, Usuarios).
* **RNF-06: Pipeline CI/CD:** El repositorio debe contar con integración y despliegue continuo para asegurar que cada commit pase las pruebas de calidad antes de integrarse.

### 2.3 Usabilidad y Seguridad
* **RNF-07: Interfaz Web Responsive:** La aplicación debe ser completamente funcional y adaptable a dispositivos móviles, tablets y computadores de escritorio.
* **RNF-08: Autenticación y Autorización:** El acceso al sistema debe estar restringido mediante tokens (JWT) y roles definidos (Administrador, Recepcionista, Mecánico).
* **RNF-09: Disponibilidad:** El sistema debe estar desplegado en un entorno de nube que garantice una disponibilidad del 99% durante las horas de operación comercial.

---

## 3. Matriz de Prioridad de Requisitos

| ID | Nombre del Requisito | Prioridad | Riesgo Asociado |
| :--- | :--- | :--- | :--- |
| **RF-01** | Captura IoT | **Crítica** | Limitaciones hardware ESP32 |
| **RF-02** | Procesamiento OCR | **Crítica** | Baja precisión en placas sucias |
| **RF-04** | Gestión de Órdenes | **Alta** | Errores en flujo de negocio |
| **RF-05** | Control de Inventario | **Alta** | Descuadre de stock físico |
| **RNF-01** | Precisión > 95% | **Crítica** | Inconsistencia de datos |
| **RNF-07** | Interfaz Responsive | **Media** | Baja adopción por mecánicos |

## 10. Diagrama de Red 
# Diagrama de Red PERT — Proyecto SIG-Motos

##  Descripción
Este diagrama PERT representa la planificación del proyecto SIG-Motos, considerando dependencias entre actividades, tiempos estimados mediante técnica PERT y cálculo de ruta crítica.

[Diagrama de Red]
<img width="1571" height="531" alt="Diagrama sin título drawio (1)" src="https://github.com/user-attachments/assets/db58a9d6-612c-4adb-af1f-fc6152d1081c" />

---

##  Tabla de Actividades (PERT)

| ID | Actividad | Predecesoras | TE (semanas) | ES | EF | LS | LF | Holgura |
|----|----------|-------------|--------------|------|------|------|------|---------|
| A | Plan Proyecto | - | 1.08 | 0.00 | 1.08 | 0.00 | 1.08 | 0 |
| B | Arquitectura | A | 1.08 | 1.08 | 2.16 | 1.08 | 2.16 | 0 |
| C | Modelado API/DB | B | 1.17 | 2.16 | 3.33 | 2.16 | 3.33 | 0 |
| H | Preprocesamiento OCR | C | 1.08 | 3.33 | 4.41 | 3.33 | 4.41 | 0 |
| I | Motor OCR | H | 2.17 | 4.41 | 6.58 | 4.41 | 6.58 | 0 |
| E | Firmware IoT | C | 2.00 | 3.33 | 5.33 | 4.00 | 6.00 | 0.67 |
| F | Conectividad | E | 1.08 | 5.33 | 6.41 | 5.50 | 6.50 | 0.17 |
| J | Backend Core | C | 2.00 | 3.33 | 5.33 | 4.00 | 6.00 | 0.67 |
| K | Persistencia | J | 1.08 | 5.33 | 6.41 | 5.50 | 6.50 | 0.17 |
| N | Frontend UI | C | 2.00 | 3.33 | 5.33 | 4.00 | 6.00 | 0.67 |
| O | Integración | N | 1.08 | 5.33 | 6.41 | 5.50 | 6.50 | 0.17 |
| Q | Pruebas Integración | I, F, K | 1.08 | 6.58 | 7.66 | 6.58 | 7.66 | 0 |
| R | Pruebas OCR | Q | 1.08 | 7.66 | 8.74 | 7.66 | 8.74 | 0 |
| S | Despliegue | R, O | 1.08 | 8.74 | 9.82 | 8.74 | 9.82 | 0 |
| T | Instalación | S | 1.08 | 9.82 | 10.90 | 9.82 | 10.90 | 0 |
| U | Documentación | T | 1.08 | 10.90 | 11.98 | 10.90 | 11.98 | 0 |

---
## Diagrama de red
![alt](url)

---

##  Ruta Crítica

A → B → C → H → I → Q → R → S → T → U

---

##  Duración del Proyecto

Duración total ≈ 11.98 semanas (~12 semanas)

---

##  Holguras del Proyecto

### Actividades con holgura (no críticas)

| Actividad | Holgura (semanas) |
|----------|------------------|
| E | 0.67 |
| F | 0.17 |
| J | 0.67 |
| K | 0.17 |
| N | 0.67 |
| O | 0.17 |

---

##  Interpretación

- Las actividades en la ruta crítica tienen holgura = 0  
- Cualquier retraso en ellas afecta directamente la duración del proyecto  
- Las actividades con holgura pueden retrasarse ligeramente sin impactar el tiempo total  

---

##  Holgura Total del Proyecto

Tiempo disponible: 13 semanas  
Tiempo estimado: ~12 semanas  
Holgura global: ~1 semana  

---

##  Conclusión

El proyecto SIG-Motos presenta:

- Un flujo crítico claramente definido  
- Actividades paralelas que permiten flexibilidad  
- Un margen aproximado de 1 semana para gestión de riesgos  
