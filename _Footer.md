## 11. EDT

### 1. Diagrama edt (wbs)

<p align="center">
  <img src="https://github.com/user-attachments/assets/3a0dc690-564a-46d7-acd9-589cf5800a20" 
       alt="EDT" 
       width="900">
</p>

### 2. Estructura organizacional (obs)

<p align="center">
  <img src="https://github.com/user-attachments/assets/953bc8e7-4c06-466a-ab11-8455ff9fcaaf" 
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

Nota: Acta oficial del proyecto **SIG-Motos — Periodo académico 2026-1**
Versión 1.3 — 17 marzo 2026