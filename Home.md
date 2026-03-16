# Acta de Constitución del Proyecto SIG-Motos

## Descripción Completa del Proyecto

**Sistema Inteligente de Gestión para Talleres de Motos (SIG-Motos)** es una solución tecnológica integral diseñada para digitalizar y optimizar los procesos operativos de **empresas medianas y grandes de talleres de motocicletas** en Colombia. Este sistema minimiza el tiempo de registro de vehículos y errores humanos mediante automatización del ingreso vía visión artificial, gestión inteligente de inventarios, trazabilidad completa de mantenimientos y control optimizado de órdenes de trabajo.

El proyecto integra tecnologías IoT (ESP32-CAM), visión artificial (OCR para placas), microservicios backend y interfaz web responsive, permitiendo reducir tiempos de atención en un 40% y generar reportes automatizados. Desarrollado bajo metodología XP con pruebas unitarias y CI/CD durante el **periodo académico 2026-1 de la Universidad del Valle**.

**Objetivo principal**: Convertir procesos manuales en flujos automatizados para empresas medianas y grandes.

**Público objetivo**: Empresas medianas y grandes de talleres de motos, enfocadas en minimizar tiempo de registro y errores humanos.

***

## CASO DE ESTUDIO

### 1. DATOS GENERALES

| Campo | Detalle |
|-------|---------|
| **Nombre del proyecto** | Sistema Inteligente de Gestión para Talleres de Motos (SIG-Motos) |
| **Patrocinador** | Secretaría General Nacional de Proyectos - SGNP |
| **Dueño del proyecto** | [Profesor/Tutor Académico - Nombre a definir] |
| **Líder del equipo** | Samuel Escobar Rivera (2266363) |
| **Cliente** | **Empresas medianas y grandes** de Talleres de Motocicletas |
| **Responsable técnico** | Equipo de desarrollo Universidad del Valle |
| **Fecha de inicio** | Marzo 2026 |
| **Fecha finalización** | **Junio 2026 (4 meses - Periodo académico 2026-1)** |
| **Fecha acta** | 14 de marzo de 2026 |
| **Lugar** | Cali, Valle del Cauca, Colombia |

#### **INTEGRANTES DEL EQUIPO DE DESARROLLO**

| Nombre | Código |
|--------|--------|
| Juan David Pérez Valencia | 2266289 |
| Joseph David Herrera Libreros | 2266309 |
| Juan David Cuellar López | 2266087 |
| César David Peñaranda Melo | 2266265 |
| Jhonatan Andrés Diosa Garzón | 2259535 |
| **Samuel Escobar Rivera** *(Líder/Orientador)* | 2266363 |

### 2. DEFINICIÓN DEL PROBLEMA

> Empresas medianas y grandes de talleres de motocicletas enfrentan ineficiencias en registro de ingreso, falta de trazabilidad mantenimientos y procesos manuales propensos a errores humanos. Desconexión entre llegada vehículo y gestión datos retrasa atención y control inventarios.

### 3. OBJETIVOS Y CRITERIOS DE ÉXITO

| Objetivo | Criterios de evaluación |
|----------|-------------------------|
| Automatizar ingreso vehículos mediante visión artificial | Tasa éxito OCR > 95% captura placas ESP32-CAM |
| Sistema gestión historial/servicios **minimización errores** | Integridad datos + tiempo consulta < 2s |
| Calidad técnica software (XP) periodo académico | Cobertura pruebas > 85% + CI/CD |

### 4. ALCANCE DEL PROYECTO

#### **DENTRO DEL ALCANCE** *(Periodo 2026-1)*
- Firmware ESP32-CAM + OCR registro automatizado
- Interfaz web responsive (inventarios/clientes medianos-grandes)
- Automatización flujos mantenimiento **reducción errores**
- Microservicios backend APIs REST escalables

#### **FUERA DEL ALCANCE**
- Reparación física/venta repuestos
- Integración ERP externos
- App móvil nativa
- Soporte hardware motocicletas

### 5. SUPOSICIONES

- ✅ Wi-Fi constante talleres medianos/grandes
- ✅ Usuarios conocimientos básicos web
- ✅ Servidores soportan concurrencia empresas medianas
- ✅ Placas legibles OCR (>95%)

### 6. RESTRICCIONES

| Restricción | Detalle |
|-------------|---------|
| **Duración** | **4 meses periodo académico 2026-1** |
| **Presupuesto** | Recursos universitarios/SGNP |
| **Cronograma** | Alineado calendario académico |
| **Tecnología** | Microservicios + seguridad |

### 7. RIESGOS PRINCIPALES

| Riesgo | Impacto | Probabilidad | Dueño | Mitigación |
|--------|---------|--------------|-------|------------|
| Retraso académico | Incumplimiento periodo 2026-1 | Alta | Samuel Escobar | Hitos semanales |
| Fallo Wi-Fi | Retraso IoT | Media | Joseph Herrera | Testing local |
| Sobrecarga equipo estudiantes | Calidad código | Media | Juan Pérez | Rotación tareas |

### 8. Matriz de Identificación de Riesgos

| # | Categoría | Riesgo | Impacto Cuantificable | Señal Temprana |
|---|---|---|---|---|
| 1 | Técnicos | Precisión del OCR en lectura de placas | +25% tiempo de registro | Alta tasa de lecturas incorrectas |
| 2 | Técnicos | Limitaciones hardware ESP32-CAM | -15% a 20% eficacia registro | Imágenes borrosas o procesamiento lento |
| 3 | Técnicos | Datos insuficientes entrenamiento OCR | +20% tiempo de desarrollo | Baja precisión en fase de validación |
| 4 | Técnicos | Latencia y estabilidad de conexión | Aumento tiempo de respuesta | Retrasos constantes envío de imágenes |
| 5 | Técnicos | Inconsistencia en calidad de captura | Errores identificación de placa | Capturas borrosas o poca luz |
| 6 | Técnicos | Sincronización de datos y concurrencia | Fallos en experiencia de usuario | Consultas BD sin resultados correctos |
| 7 | Operativos | Cobertura insuficiente pruebas de carga | Cuellos de botella en atención | Time-out >10 peticiones simultáneas |
| 8 | Operativos | Discrepancia entorno vs hardware real | Baja adopción de usuarios | Feedback negativo pruebas de usuario |
| 9 | Operativos | Fugas flujo edge cases inventario | Descuadres stock físico/digital | Stock negativo en pruebas funcionales |
| 10 | Operativos | Interfaz compleja para usuarios | Errores en registros o retrasos | Necesidad frecuente de soporte |
| 11 | Operativos | Lentitud interfaz en alta carga | Retrasos en atención de clientes | Frontend con carga lenta de datos |
| 12 | Operativos | Compatibilidad con navegadores | Funciones no disponibles | Errores visuales en equipos antiguos |
| 13 | Externos | Interrupción del proveedor de nube | Caída total del sistema SIG-MOTOS | Alertas inactividad panel de salud |
| 14 | Externos | Modificación de APIs de terceros | Desconfiguración de funciones | Comunicados depreciación versiones |
| 15 | Externos | Saturación de red por ataques DDoS | Bloqueo del tráfico legítimo | Aumento anómalo de peticiones logs |
| 16 | Humanos | Retraso compromisos académicos | +25% tiempos de entrega | Commits <1/semana por integrante |
| 17 | Humanos | Desbalance en carga laboral | +30% errores de código | Pendientes Trello >3 por integrante |
| 18 | Humanos | Fallas comunicación asincrónica | -20% entregas planificadas | Issues duplicados en GitHub |

---

# Descripción Detallada de los Riesgos

---

# Riesgos Técnicos

## 1. Precisión del OCR en la lectura de placas
Debido a condiciones ambientales como baja iluminación o suciedad en las placas en motocicletas, podría ocurrir una baja precisión en el reconocimiento OCR de las placas, lo que impactaría el registro automático de los vehículos en el sistema generando errores o la necesidad de corrección manual, incrementando hasta en un **25% el tiempo de registro**.

**Señal temprana:**  
Alta tasa de lecturas incorrectas o fallidas del OCR durante las pruebas del sistema.

---

## 2. Limitaciones de hardware (ESP32-CAM)
Debido a que las capacidades del dispositivo **ESP32-CAM** para procesar, almacenar y capturar imágenes son muy limitadas, podría ocurrir que el modelo OCR se vea limitado, reduciendo la eficacia del proceso de registro entre un **15% y un 20%**.

**Señal temprana:**  
Imágenes borrosas o tiempos de procesamiento prolongados durante las pruebas.

---

## 3. Datos reales insuficientes para el entrenamiento
Debido a la falta de imágenes reales de matrículas disponibles para entrenar y probar un modelo OCR, podría ocurrir una precisión deficiente del sistema, incrementando el **tiempo de desarrollo en aproximadamente un 20%**.

**Señal temprana:**  
Resultados de baja precisión en las pruebas del modelo OCR durante la fase de validación.

---

## 4. Latencia y Estabilidad de la Conexión (IoT - Servidor)
Debido a que el sistema depende de la conexión WiFi para que el ESP32-CAM envíe las imágenes al servidor, podría ocurrir que la señal en el taller sea débil o la imagen muy grande, aumentando el **tiempo de respuesta del sistema**.

**Señal temprana:**  
Retrasos constantes en el envío de imágenes o pérdida frecuente de conexión WiFi.

---

## 5. Inconsistencia en la Calidad de Captura y Precisión del OCR
Debido a las limitaciones de la cámara del ESP32-CAM (sin autoenfoque y lente básico), podrían generarse imágenes de baja calidad por vibraciones o reflejos.

**Impacto:**  
Errores en el reconocimiento de placas y necesidad de registro manual.

**Señal temprana:**  
Capturas borrosas o con poca iluminación.

---

## 6. Sincronización de Datos y Concurrencia (AI - Base de Datos)
Debido a la integración entre OCR y base de datos, errores de reconocimiento o múltiples solicitudes simultáneas podrían generar inconsistencias.

**Impacto:**  
Fallos en la experiencia del usuario o registros duplicados.

**Señal temprana:**  
Consultas a la base de datos que no devuelven resultados correctos.

---

# Riesgos Operativos

## 7. Cobertura Insuficiente en Pruebas de Carga
Si el entorno de pruebas no simula adecuadamente la demanda real, el sistema podría ralentizarse o colapsar.

**Impacto:**  
Cuellos de botella en la atención del taller.

**Señal temprana:**  
Tiempos de carga superiores a **5 segundos** o errores **Time-out** con más de **10 peticiones simultáneas**.

---

## 8. Discrepancia entre el Entorno de Pruebas y el Hardware Real
Las pruebas en computadores de escritorio podrían no reflejar el comportamiento en dispositivos móviles usados por los mecánicos.

**Impacto:**  
Baja adopción del sistema.

**Señal temprana:**  
Botones pequeños, texto ilegible o feedback negativo en pruebas UAT.

---

## 9. Fugas de Flujo en Casos de Borde del Inventario
Escenarios no contemplados en pruebas podrían generar inconsistencias en el manejo de inventario.

**Impacto:**  
Descuadres entre stock físico y digital.

**Señal temprana:**  
Valores negativos en el inventario.

---

## 10. Interfaz compleja para usuarios del taller
Una interfaz poco intuitiva podría dificultar el uso por parte de mecánicos o recepcionistas.

**Impacto:**  
Errores en registros o retrasos en la atención.

**Señal temprana:**  
Usuarios que requieren asistencia frecuente.

---

## 11. Lentitud de la interfaz en alta carga
Muchas solicitudes al backend podrían ralentizar el sistema.

**Impacto:**  
Retrasos en la atención a clientes.

**Señal temprana:**  
Carga lenta de datos en el frontend.

---

## 12. Problemas de compatibilidad con navegadores
Diferentes navegadores o equipos antiguos podrían generar errores visuales.

**Impacto:**  
Funciones críticas no disponibles.

**Señal temprana:**  
Errores detectados en pruebas cross-browser.

---

# Riesgos Externos

## 13. Interrupción del Proveedor de Nube
Fallos técnicos o desastres en centros de datos del proveedor podrían provocar la caída del sistema.

**Impacto:**  
Indisponibilidad total del sistema SIG-MOTOS.

**Señal temprana:**  
Alertas en el panel de salud del proveedor.

---

## 14. Modificación de APIs de Terceros
Cambios en servicios externos podrían afectar la integración del sistema.

**Impacto:**  
Reprogramación o aumento de costos.

**Señal temprana:**  
Comunicados de depreciación de versiones.

---

## 15. Saturación de Red por Ataques DDoS
Ataques externos podrían saturar el tráfico del sistema.

**Impacto:**  
Bloqueo del tráfico legítimo.

**Señal temprana:**  
Aumento anómalo de peticiones en los logs.

---

# Riesgos Humanos

## 16. Retraso por compromisos académicos
Los integrantes del equipo tienen múltiples responsabilidades académicas.

**Impacto:**  
Incremento del **25% en los tiempos de entrega**.

**Señal temprana:**  
Menos de **1 commit semanal por integrante**.

---

## 17. Desbalance en la carga laboral
Distribución desigual de tareas podría generar sobrecarga en algunos integrantes.

**Impacto:**  
Aumento del **30% en errores de código**.

**Señal temprana:**  
Pendientes acumulados en Trello.

---

## 18. Fallas en comunicación asincrónica
La comunicación mediante WhatsApp y GitHub podría generar malentendidos.

**Impacto:**  
Reducción del **20% en entregas semanales**.

**Señal temprana:**  
Issues duplicados o tareas repetidas.
### 9. INTERESADOS

1. **Empresas medianas/grandes talleres** (clientes)
2. Mecánicos/usuarios finales
3. **Dueño proyecto** (Profesor/Tutor)
4. Universidad del Valle
5. SGNP (patrocinador)
6. Proveedores IoT
7. Autoridades tránsito
8. Clientes talleres
9. Proveedores repuestos
10. Comunidad GitHub

### 10. HITOS PRINCIPALES *(Periodo 2026-1)*

| Hito | Fecha Esperada | Responsable |
|------|----------------|-------------|
| Prototipo OCR | 15/04/2026 | Joseph Herrera |
| Beta web | 15/05/2026 | Juan Cuellar |
| Pruebas integrales | 01/06/2026 | César Peñaranda |
| Entrega final | **30/06/2026** | Samuel Escobar |

***

## APROBACIONES

**________________________**  
*Dueño del Proyecto (Profesor/Tutor)*  
Fecha: ____/____/2026  

**Samuel Escobar Rivera (2266363)**  
*Líder del Equipo de Desarrollo*  
Fecha: ____/____/2026  

***

> **Nota**: Acta oficial SIG-Motos **periodo académico 2026-1 (4 meses)**. [sig-motos](https://github.com/usuario/sig-motos) | v1.3 | 14 marzo 2026 | **Ajustes duración + roles actualizados**