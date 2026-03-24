## 11. EDT

### 1. Diagrama edt (wbs)

<p align="center">
  <img src="https://github.com/user-attachments/assets/e162c3f9-9e82-47f0-bc5b-2230ca3e26bb" 
       alt="EDT" 
       width="900">
</p>

### 2. Estructura organizacional (obs)

<p align="center">
  <img src="https://github.com/user-attachments/assets/40860798-272e-41d5-af62-71468ee11b0b" 
       alt="Estructura Organizacional" 
       width="900">
</p>


## 3. Diccionario de la EDT (WBS Dictionary)

| ID | Nombre del Paquete | Descripción | Entregables | Criterios de aceptación (DoD) | Exclusiones | Supuestos | Dependencias | Responsable | Esfuerzo | Duración | Riesgos | Métricas |
|----|--------------------|-------------|-------------|--------------------------------|-------------|-----------|--------------|-------------|----------|----------|---------|----------|
| **1.2.1** | Firmware ESP32-CAM | Programación del dispositivo para capturar imágenes de placas y enviarlas al servidor mediante HTTP o WebSockets. | Código fuente del firmware (.ino / .cpp) y esquema de conexión. | Captura de imagen enviada y recibida correctamente por el servidor en menos de 1 segundo. | No incluye diseño físico o carcasa del dispositivo. | Existencia de red Wi-Fi estable en el punto de prueba. | Ninguna | Joseph David Herrera Libreros | 24h | 4 días | Limitaciones de memoria del ESP32 o sobrecalentamiento del dispositivo. | Porcentaje de imágenes transmitidas sin pérdida. |
| **1.2.3** | Implementación del motor OCR | Desarrollo del sistema de visión artificial para reconocer caracteres en placas de motocicletas colombianas. | Script de procesamiento y modelo de inteligencia artificial configurado. | Tasa de reconocimiento superior al **95%** en condiciones estándar. | No incluye reconocimiento facial ni identificación de marcas de motocicletas. | Las placas mantienen el formato estándar nacional. | 1.2.1 Captura de imagen | Joseph David Herrera Libreros | 40h | 7 días | Baja precisión por suciedad, iluminación o ángulo de la cámara. | Porcentaje de precisión del motor OCR. |
| **1.3.1** | Diseño de Arquitectura y API | Definición de la arquitectura basada en microservicios, contratos de API y estructura de base de datos. | Documentación OpenAPI/Swagger y diagrama entidad-relación. | Contratos de API aprobados y base de datos normalizada en **3FN**. | No incluye implementación de lógica de negocio compleja. | El servidor de despliegue soporta Docker. | 1.1.1 Acta de Constitución del Proyecto | Jhonatan Andrés Diosa Garzón | 16h | 3 días | Cambios en requerimientos de datos durante el desarrollo. | Número de endpoints documentados vs implementados. |
| **1.4.1** | Diseño UI/UX Responsive | Creación de prototipos visuales y diseño de la interfaz adaptable a dispositivos móviles y escritorio. | Mockups en Figma y librería de componentes de interfaz. | Prototipo validado por el líder del proyecto y diseño completamente responsive. | No incluye diseño de logos ni contenido publicitario. | Los usuarios utilizan navegadores actualizados. | 1.3.1 Contratos de API | Juan David Cuellar López | 20h | 4 días | Retroalimentación negativa de usuarios respecto a la usabilidad. | Tiempo de carga inicial del DOM (LCP). |
| **1.5.4** | Validación de Cobertura de Pruebas | Ejecución de pruebas unitarias e integración para asegurar estabilidad del código. | Reporte de cobertura de código y bitácora de errores. | Cobertura de pruebas mayor al **85%** y ausencia de errores críticos abiertos. | No incluye pruebas avanzadas de seguridad. | El entorno CI/CD está operativo. | 1.3.2 y 1.4.3 Implementaciones funcionales | César David Peñaranda Melo | 32h | Durante todo el sprint | Las pruebas no detectan errores en casos límite del sistema. | Porcentaje de cobertura y número de bugs por KLOC. |
| **1.1.2** | Gestión de Riesgos y Cumplimiento | Seguimiento continuo de la matriz de riesgos y aplicación de estrategias de mitigación. | Matriz de riesgos actualizada y plan de contingencia. | Aprobación de hitos semanales sin retrasos críticos. | No incluye gestión financiera del patrocinador. | El equipo reporta bloqueos en reuniones diarias. | Ninguna | Juan David Pérez Valencia | 12h | Durante todo el proyecto | Desbalance en la carga de trabajo del equipo. | Índice de desempeño del cronograma (SPI). |


## 4. Matriz de Asignación de Responsabilidades (RACI)

La siguiente matriz define las responsabilidades de cada integrante del equipo en relación con los paquetes de trabajo definidos en la EDT del proyecto **SIG-Motos**.

| ID WBS | Paquete de Trabajo | Samuel Escobar (PO) | Joseph Herrera (IoT/IA) | Jhonatan Diosa (Backend) | Juan Cuellar (Frontend) | César Peñaranda (QA) | Juan Pérez (Riesgos) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1.2** | Gestión de Riesgos y Cumplimiento | **A** | **C** | **C** | **C** | **C** | **R** |
| **1.2.1** | Firmware ESP32-CAM | **I** | **A/R** | **C** | **I** | **I** | **I** |
| **1.2.3** | Implementación del motor OCR | **I** | **A/R** | **C** | **I** | **C** | **I** |
| **1.3.1** | Diseño de Arquitectura y API | **I** | **C** | **A/R** | **C** | **I** | **I** |
| **1.4.1** | Diseño UI/UX Responsive | **A** | **I** | **I** | **R** | **C** | **I** |
| **1.5.4** | Validación de Cobertura de Pruebas | **I** | **I** | **C** | **C** | **A/R** | **I** |

---

### Definiciones de la Matriz RACI

- **R (Responsible):** Integrante que ejecuta directamente la tarea y es responsable de su desarrollo técnico.  
- **A (Accountable):** Integrante que responde por la correcta finalización de la tarea y toma decisiones finales. Solo debe existir **un responsable final por actividad**.  
- **C (Consulted):** Integrantes que aportan conocimiento o asesoría y con quienes existe comunicación bidireccional durante la tarea.  
- **I (Informed):** Integrantes que deben mantenerse informados sobre el progreso o resultados de la tarea, pero no participan directamente en su ejecución.

## 5. Cronograma, Presupuesto y Gestión de Riesgos — Proyecto SIG-Motos

Para avanzar en la planificación detallada de **SIG-Motos**, este paso integra la ejecución técnica con la viabilidad financiera y la mitigación de fallos. A continuación, se presenta la integración del cronograma, presupuesto y gestión de riesgos basada en los paquetes de trabajo (WBS) y los roles (OBS).

---

## 5.1 Cronograma de Actividades y Dependencias

Se desglosan los paquetes de trabajo en actividades accionables con sus respectivas relaciones lógicas.

| ID WBS | Actividad | Duración | Dependencia | Tipo |
| :--- | :--- | :--- | :--- | :--- |
| **1.1.2** | Monitoreo semanal de riesgos y carga laboral | Recurrente | — | — |
| **1.2.1a** | Configuración de protocolos de red en ESP32 | 2 días | — | Comienzo |
| **1.2.1b** | Pruebas de captura y envío de buffer de imagen | 2 días | 1.2.1a | FS (Fin-Comienzo) |
| **1.3.1a** | Definición de contratos de API y esquema DB | 2 días | — | Comienzo |
| **1.3.1b** | Configuración de contenedores Docker (Backend) | 1 día | 1.3.1a | FS |
| **1.2.3a** | Entrenamiento o ajuste de modelo OCR (Tesseract/IA) | 4 días | 1.2.1b | FS |
| **1.2.3b** | Integración de microservicio OCR con API | 3 días | 1.3.1a, 1.2.3a | SS (Comienzo-Comienzo) |
| **1.4.1a** | Maquetación de vistas responsive (Dashboard) | 2 días | 1.3.1a | FS |
| **1.4.1b** | Consumo de servicios de historial y pedidos | 2 días | 1.4.1a | FS |
| **1.5.4a** | Implementación de Unit Tests y Reporte Jacoco | 4 días | 1.2.3b, 1.4.1b | FS |

---

## 5.2 Estimación de Costos (Basado en OBS)

Se establece una tarifa horaria estimada por rol para proyectar el costo del esfuerzo técnico.  
Las tarifas están estimadas en **COP (Pesos Colombianos)** para perfiles junior o estudiantes.

| ID WBS | Paquete | Rol Responsable | Esfuerzo (h) | Tarifa/h | Costo Total |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1.1.2** | Gestión de Riesgos | Juan Pérez | 12 | $18,000 | $216,000 |
| **1.2.1** | Firmware ESP32-CAM | Joseph Herrera | 24 | $22,000 | $528,000 |
| **1.2.3** | Motor OCR | Joseph Herrera | 40 | $22,000 | $880,000 |
| **1.3.1** | Arquitectura y API | Jhonatan Diosa | 16 | $22,000 | $352,000 |
| **1.4.1** | Diseño UI/UX | Juan Cuellar | 20 | $20,000 | $400,000 |
| **1.5.4** | Validación de Pruebas | César Peñaranda | 32 | $18,000 | $576,000 |
| **N/A** | Dirección de Proyecto | Samuel Escobar | 20 | $25,000 | $500,000 |
| **TOTAL** |  |  | **164h** |  | **$3,452,000** |

---

## 5.3 Matriz Integrada de Riesgos y Calidad

Esta matriz vincula los paquetes de trabajo con el catálogo de riesgos (**RBS**) y las métricas que aseguran el éxito de cada entregable.

| ID WBS | Riesgo Asociado (RBS) | Estrategia de Respuesta | Métrica de Calidad | Meta (KPI) |
| :--- | :--- | :--- | :--- | :--- |
| **1.2.1** | Limitación de Hardware | Mitigar: Implementar compresión de imagen antes del envío. | Pérdida de paquetes | < 1% |
| **1.2.3** | Precisión OCR baja | Mitigar: Usar preprocesamiento de contraste y nitidez. | Tasa de Acierto | > 95% |
| **1.3.1** | Cambios en Requisitos | Evitar: Congelar contratos de API después de la semana 4. | Cumplimiento OpenAPI | 100% |
| **1.4.1** | Feedback negativo de usuarios | Aceptar: Realizar ajustes menores tras la versión Beta Web. | Latencia (LCP) | < 2.0s |
| **1.5.4** | Errores en casos límite | Mitigar: Automatizar pruebas de integración en el CI/CD. | Cobertura de Código | > 85% |
| **1.1.2** | Desbalance de carga del equipo | Mitigar: Rotación de tareas y control mediante Daily Scrum. | Índice SPI | 1.0 |

---

## 5.4 Notas de Implementación para la Wiki

1. **Calendario:** El periodo académico 2026-1 incluye semanas de receso (como Semana Santa), las cuales deben marcarse como tiempo no laborable dentro del cronograma real del proyecto.

2. **Costos:** Aunque el proyecto es académico, registrar costos permite simular un entorno profesional de desarrollo y gestión de proyectos de software.

3. **Calidad:** El uso de herramientas como **SonarQube** o **Jacoco** permitirá automatizar la medición de calidad y cobertura del paquete **1.5.4** dentro del pipeline de integración continua.

Nota: Acta oficial del proyecto **SIG-Motos — Periodo académico 2026-1**
Versión 1.3 — 17 marzo 2026