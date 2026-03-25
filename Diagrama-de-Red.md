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