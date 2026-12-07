# Documento de Diagramas UML 2.5 — Plataforma MallOps

**Institución:** Universidad Nacional Experimental de Guayana (UNEG)  
**Unidad Curricular:** Ingeniería de Software I (`14722636`) — Sección `2026-2`  
**Docente:** Ing. Dubraska Roca  
**Proyecto:** **Problema #42 — MallOps:** *Plataforma integral para la administración de Centros Comerciales, Renta Variable por Ventas y Gastos Comunes Ponderados*  
**Herramienta de Modelado:** **Visual Paradigm Community Edition 18.1**  
**Archivo Fuente Editable (`.vpp`):** [MallOps_UML.vpp](diagramas/MallOps_UML.vpp)  

---

## Índice de Diagramas Exportados desde Visual Paradigm CE 18.1

| N° | Diagrama UML 2.5 | Tipo | Semanas / Reglas Cubiertas | Imagen Exportada (PNG) |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Casos de Uso General** | *Use Case Diagram* | Semana 4 · 4 Subsistemas (`CU-01`..`CU-11`), `«include»`, `«extend»` | [01_Casos_de_Uso_General.png](diagramas/vp/01_Casos_de_Uso_General.png) |
| **2** | **Prorrateo Iterativo de Caps** | *Activity Diagram* | Semana 4 · `RN-07` (`D-04`, `D-05`, `D-06`), convergencia y *edge case* | [02_Actividad_Prorrateo_Caps.png](diagramas/vp/02_Actividad_Prorrateo_Caps.png) |
| **3** | **Detección Z-Score y Auditoría** | *Activity Diagram* | Semana 4 · `RN-04`, `RN-05`, `RN-06`, *Fork* paralelo `n8n + IA` | [03_Actividad_Auditoria_ZScore.png](diagramas/vp/03_Actividad_Auditoria_ZScore.png) |
| **4** | **Ciclo Mensual End-to-End** | *Activity Diagram* | Semana 4 · Flujo integrado de los 4 subsistemas | [04_Actividad_Ciclo_Mensual_E2E.png](diagramas/vp/04_Actividad_Ciclo_Mensual_E2E.png) |
| **5** | **Clases del Dominio MallOps** | *Class Diagram* | Semana 5 · 13 clases, composición, multiplicidades y *Audit Trail* | [05_Clases_Dominio_MallOps.png](diagramas/vp/05_Clases_Dominio_MallOps.png) |
| **6** | **Secuencia: Liquidación Dual** | *Sequence Diagram* | Semana 5 · `RN-01`, `RN-07`, `RN-13` (`alt`), `loop` de *caps*, `n8n` | [06_Secuencia_Liquidacion_Dual.png](diagramas/vp/06_Secuencia_Liquidacion_Dual.png) |
| **7** | **Secuencia: Auditoría n8n + IA** | *Sequence Diagram* | Semana 5 · `RN-05`, `RN-06` (`alt |Z|>3.0`), invocación IA y tokens | [07_Secuencia_Auditoria_n8n_IA.png](diagramas/vp/07_Secuencia_Auditoria_n8n_IA.png) |

---

## 1. Diagrama de Casos de Uso General (`CU-01`..`CU-11`)

Modela la frontera de la **Plataforma MallOps** con sus cinco actores (*Gestor Comercial / Leasing*, *Encargado de Locatario*, *Contador / Finanzas*, *Auditor de Campo* y *n8n / Motor IA*) y los once casos de uso principales agrupados por los cuatro subsistemas, incluyendo relaciones obligatorias `«include»` y condicionales `«extend»`.

![Diagrama de Casos de Uso General — Visual Paradigm CE](diagramas/vp/01_Casos_de_Uso_General.png)

---

## 2. Diagrama de Actividades — Prorrateo Iterativo de *Caps* (`RN-07`)

Representa el algoritmo iterativo de punto fijo para el prorrateo de Gastos Comunes Ponderados cuando existen tiendas ancla con tope contractual (*cap*). Incorpora el nodo de unión (*MergeNode*) para las iteraciones, verificación del límite `N_max` (`D-06`) y control explícito del caso borde donde `Suma(caps) < G`.

![Diagrama de Actividades Prorrateo Iterativo de Caps — Visual Paradigm CE](diagramas/vp/02_Actividad_Prorrateo_Caps.png)

---

## 3. Diagrama de Actividades — Detección Estadística (`Z-Score`) y Auditoría (`RN-04`, `RN-05`, `RN-06`)

Describe el flujo desde la declaración de Cierres Z diarios y liquidaciones POS por parte del locatario, el cálculo del `Z-Score robusto` (`Mediana + MAD`) y la bifurcación paralela (*ForkNode*) cuando `|Z| > 3.0` para despachar simultáneamente la alerta `n8n + IA` (con registro de *tokens*) y la inspección en campo (*Punto Fijo / Compra Misteriosa*).

![Diagrama de Actividades Detección Z-Score y Auditoría — Visual Paradigm CE](diagramas/vp/03_Actividad_Auditoria_ZScore.png)

---

## 4. Diagrama de Actividades — Ciclo Mensual de Negocio *End-to-End*

Integra en un flujo continuo la secuencia completa del período mensual a través de los 4 subsistemas de **MallOps** (`S1 Contratos → S2 Auditoría → S3 Liquidación Dual y Prorrateo → S4 Cobranza, Marketing y Caución`), con ejecución concurrente de notificaciones `n8n + IA` y persistencia inmutable en *Audit Trail* (`RN-14`).

![Diagrama de Actividades Ciclo Mensual End-to-End — Visual Paradigm CE](diagramas/vp/04_Actividad_Ciclo_Mensual_E2E.png)

---

## 5. Diagrama de Clases del Dominio (`MallOps`)

Define el modelo estructural orientado a objetos del dominio inmobiliario y financiero con 13 clases tipadas, atributos privados (`-`), operaciones públicas (`+`) con tipos de retorno, relaciones de composición (`Contrato ◆─ ContratoVersion`, `ContratoVersion ◆─ EscalaRentaVariable`), multiplicidades en ambos extremos y trazabilidad (`«trace»`) hacia `AuditTrailEntry`.

![Diagrama de Clases del Dominio MallOps — Visual Paradigm CE](diagramas/vp/05_Clases_Dominio_MallOps.png)

---

## 6. Diagrama de Secuencia — Motor de Liquidación Dual Idempotente

Detalla la interacción temporal entre *Contador Finanzas*, *UI React 19 (Inertia)*, *Laravel 12 / Ziggy*, *Motor Liquidación*, *PostgreSQL (ACID)* y *AuditTrail & n8n*. Incluye un fragmento combinado `alt` para garantizar idempotencia (`RN-13`) por clave/hash y un fragmento `loop` para la convergencia iterativa de *caps* (`RN-07`).

![Diagrama de Secuencia Motor de Liquidación Dual — Visual Paradigm CE](diagramas/vp/06_Secuencia_Liquidacion_Dual.png)

---

## 7. Diagrama de Secuencia — Ingesta Cierre Z, `Z-Score` y Flujo `n8n` + IA

Modela la carga de archivos Cierre Z (CSV/XML), la depuración de ventas netas (`RN-05`), la evaluación del `Z-Score robusto` (`RN-06`) y el fragmento combinado `alt [|Z_robusto| > 3.0]` que activa de forma asíncrona el flujo `n8n`, la invocación de IA con conteo de *tokens*, la orden al auditor de campo y el registro inmutable en `AuditTrail`.

![Diagrama de Secuencia Ingesta Cierre Z y Flujo n8n IA — Visual Paradigm CE](diagramas/vp/07_Secuencia_Auditoria_n8n_IA.png)

---

## Anexo: Diagramas Complementarios de Gestión y Prototipado

Además de los 7 diagramas UML 2.5 elaborados en **Visual Paradigm Community Edition 18.1**, el proyecto incluye las siguientes vistas complementarias de arquitectura sistémica (TGS), gestión **Kanban** y prototipado UI/UX del Hito 1:

- **Modelo Sistémico TGS y Stack Tecnológico Ampliado:** [01_sistema_tgs_arquitectura.png](diagramas/01_sistema_tgs_arquitectura.png)
- **Tablero Kanban, Límites WIP y Diagrama de Flujo Acumulado (CFD):** [02_kanban_flujo_tablero.png](diagramas/02_kanban_flujo_tablero.png)
- **Prototipo Inicial UI/UX (React 19 + Tailwind CSS 4 + Radix UI):** [08_prototipo_ui_wireframes.png](diagramas/08_prototipo_ui_wireframes.png)
