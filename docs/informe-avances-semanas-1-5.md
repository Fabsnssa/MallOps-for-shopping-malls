# Informe de Avances del Proyecto (Semanas 1 a 5) — Plataforma MallOps

**Institución:** Universidad Nacional Experimental de Guayana (UNEG)  
**Vicerrectorado Académico** — Coordinación de Ingeniería en Informática  
**Unidad Curricular:** Ingeniería de Software I (`14722636`) — Sección `2026-2`  
**Periodo Académico:** 26 de octubre de 2026 (CIVA 2026)  
**Docente:** Ing. Dubraska Roca  
**Proyecto Asignado:** **Problema #42 — MallOps:** *Plataforma integral para la administración de Centros Comerciales (Shopping Malls), Renta Variable por Ventas y Gastos Comunes Ponderados*  
**Repositorio GitHub:** [Fabsnssa/MallOps-for-shopping-malls](https://github.com/Fabsnssa/MallOps-for-shopping-malls.git)  

---

## Ficha del Equipo y Control Documental

| Campo | Detalle |
| :--- | :--- |
| **Integrantes del Equipo (4 personas)** | 1. `[Completar Nombre y Apellido — C.I.]` *(Cuenta GitHub: `Fabsnssa`)*<br>2. `[Completar Nombre y Apellido — C.I.]`<br>3. `[Completar Nombre y Apellido — C.I.]`<br>4. `[Completar Nombre y Apellido — C.I.]` |
| **Sección y Horario** | Sección `2026-2` — Modalidad a Distancia (`[Indicar Sección 1: Lunes/Miércoles o Sección 2: Martes/Jueves]`) |
| **Tema de Exposición Asignado** | `[Indicar Tema I–X asignado en Semana 1]` |
| **Alcance de este Informe** | Avances acumulados de **Semana 1 a Semana 5** (Cierre del **Hito 1 — Flujo Kanban** / equiv. Sprint 1 en aula virtual) |
| **Formato Editable** | Disponible en Markdown (`docs/informe-avances-semanas-1-5.md`) y Word (`docs/informe-avances-semanas-1-5.docx`) |
| **Documentos Base Vinculados** | [Planificación Académica](planificacion-academica.md) · [Proyecto a Resolver](../docs-diagnostico-proyecto/Proyecto%20a%20resolver.md) · [Desglose del Problema](../docs-diagnostico-proyecto/Desglose%20del%20problema.md) · [Solución Taller 1](../docs-diagnostico-proyecto/solucion-taller-1.md) · [Sustento Metodológico](../docs-diagnostico-proyecto/Sustento%20Metodol%C3%B3gico%20del%20proyecto.md) |

---

## Resumen Ejecutivo

El presente informe documenta de forma integral los artefactos de ingeniería, análisis, requisitos, modelado UML y prototipado construidos entre las **Semanas 1 y 5** de la asignatura *Ingeniería de Software I* para el proyecto **MallOps (Problema #42)**.

A lo largo de estas cinco semanas —correspondientes a la fase de diagnóstico, la **Unidad 1 (Fundamentos)**, la **Unidad 2 (Requisitos y Modelado UML I y II)** y el **Cierre del Hito 1 (equivalente al corte de Sprint 1 en el cronograma)**— el equipo consolidó bajo metodología **Kanban**:

1. **Semana 1:** Conformación del equipo, validación del plan de evaluación, estructuración del repositorio en GitHub y análisis sistémico inicial bajo la Teoría General de Sistemas (TGS), alineando el proyecto con el stack tecnológico mínimo exigido y sus herramientas extras por capa (`React 19`, `TypeScript`, `Tailwind CSS 4`, `Inertia.js v2`, `Radix UI`, `Lucide`, `Vite 6`, `Ziggy`, `PHP 8.2`, `Laravel 12`, `Eloquent ORM`, `Artisan`, `Tinker`, `PostgreSQL` + `SQLite` para pruebas, `Laravel Herd`, junto a `n8n`, `IA`, `Vercel`/Cloud y `GitHub`, compatibles con Next.js y Node.js/Supabase según el ítem 2 del baremo).
2. **Semana 2:** Fundamentación de ingeniería (deuda técnica, comparativa Cascada vs. Ágil, adopción de **Kanban**), definición de políticas explícitas **Definition of Ready (DoR)** y **Definition of Done (DoD)**, límites **WIP** por columna, construcción del **Product Backlog inicial** (`16` Historias de Usuario, `89` Story Points) mediante *Planning Poker* y puesta en marcha del **Tablero Kanban** con `6` HUs núcleo (`34` SP) para el **Hito 1**.
3. **Semana 3:** Ejecución formal del proceso de elicitación (marco de 7 actividades de Pressman & Maxim + análisis documental y talleres JAD simulados de Kendall & Kendall + ontología ISO/IEC/IEEE 42010:2022), cierre de las **10 decisiones de negocio (`D-01`..`D-10`)**, formalización de **16 reglas de negocio (`RN-01`..`RN-16`)**, **18 Requisitos Funcionales (`RF-01`..`RF-18`)**, **10 Requisitos No Funcionales (`RNF-01`..`RNF-10`)**, criterios de aceptación en formato **Given-When-Then (GWT)** y **Matriz de Trazabilidad**.
4. **Semana 4 (Modelado UML I):** Construcción del **Modelo Funcional** mediante el Diagrama de Casos de Uso General (`CU-01`..`CU-11`), fichas de especificación de casos de uso críticos y Diagramas de Actividades para el flujo de negocio de punta a punta, el algoritmo iterativo de prorrateo de *caps* (`RN-07`) y el flujo de detección estadística de anomalías con `Z-Score robusto` (`RN-04`, `RN-06`).
5. **Semana 5 (Modelado UML II y Cierre Hito 1):** Elaboración del **Diagrama de Clases del Dominio** (`13` clases principales cubriendo los 4 subsistemas y el *Audit Trail* inmutable), **Diagramas de Secuencia** (motor de liquidación dual idempotente, ingesta de Cierres Z con disparo `n8n` y versionado de adendas), demostración del **Prototipo Inicial UI/UX** (maquetas React 19 + Tailwind CSS 4 + Radix UI) y **Revisión de Flujo / Retrospectiva del Hito 1** (`6` HUs / `34` SP completadas en análisis, diseño y prototipo), reponiendo el tablero para el **Hito 2** (Semanas 6–7: arquitectura SOLID, OpenAPI, base de datos PostgreSQL/Eloquent y código funcional).

---

## Semana 1 — Conformación del Equipo, Concepción del Sistema y Alineación Tecnológica

### 1.1 Validación de Planificación y Organización del Equipo

Según el cronograma de la [Planificación Académica](planificacion-academica.md), durante la **Semana 1** se validaron los lineamientos de evaluación (`100` puntos distribuidos en participaciones `25 pts`, trabajo y exposición `15 pts`, actividades de aula virtual `10 pts`, informe del proyecto `25 pts` y defensa final `25 pts`) y se estableció la organización del equipo de 4 integrantes en el repositorio `Fabsnssa/MallOps-for-shopping-malls`.

Para articular el trabajo colaborativo bajo **Kanban** desde el inicio del proyecto, se definieron las responsabilidades funcionales dentro del equipo:

| Rol en el Proyecto | Responsabilidad Principal | Integrante Asignado |
| :--- | :--- | :--- |
| **Service Request Manager (Líder de Negocio y Backlog)** | Priorización continua del Product Backlog, reposición de tarjetas, cierre de decisiones (`D-01`..`D-10`) y validación de criterios de aceptación. | `[Asignar integrante]` |
| **Service Delivery Manager (Facilitador de Flujo Kanban)** | Gestión del tablero en GitHub Projects, control estricto de límites **WIP**, remoción de bloqueos y seguimiento de *Cycle Time* / *Throughput* y DoR/DoD. | `[Asignar integrante]` |
| **Dev — Frontend & UI/UX** | Diseño del prototipo inicial y futura implementación SPA en **React 19 + TypeScript + Tailwind CSS 4 + Radix UI + Lucide + Vite 6** (vía **Inertia.js v2**). | `[Asignar integrante]` |
| **Dev — Backend, BD & Automatización** | Modelado relacional **PostgreSQL** (`SQLite` para tests), **PHP 8.2 / Laravel 12** (`Eloquent ORM`, `Artisan`, `Tinker`, `Ziggy`), entorno **Laravel Herd**, flujos **n8n** e integración con **IA**. | `[Asignar integrante]` |

### 1.2 Concepción del Problema (#42) bajo la Teoría General de Sistemas (TGS)

Aplicando los principios de la **Teoría General de Sistemas (TGS)** descritos por **Kendall & Kendall (2011)**, **MallOps** se modela como un sistema abierto que recibe insumos contractuales, fiscales y operativos del centro comercial, los transforma mediante cuatro subsistemas interdependientes y emite liquidaciones, alertas y reportes que retroalimentan el equilibrio financiero del inmueble:

1. **Subsistema 1 — Locales y Contratos (*Tenant Mix & Leasing*):** Plano de locales, contratos de locación, llaves de ingreso en cuotas, períodos de gracia por remodelación, escalonamiento anual del VMA (por inflación o moneda dura) y tasas de renta variable diferenciadas por rubro o tramos de facturación.
2. **Subsistema 2 — Control y Auditoría de Ventas:** Recepción diaria de Cierres Z fiscales y liquidaciones POS/tarjetas, atribución omnicanal (*click & collect*), algoritmo estadístico de sospecha (`Z-Score robusto`) cruzado con flujo peatonal y gestión de inspecciones de campo (*punto fijo* y *compra misteriosa*) con aplicación de multas contractuales.
3. **Subsistema 3 — Motor de Liquidación y Expensas:** Cálculo mensual del canon dual `MAX(VMA, Ventas × %)`, prorrateo ponderado de Gastos Comunes Ordinarios y Extraordinarios por coeficientes compuestos (superficie, ubicación, consumo energético, rubro) y **redistribución iterativa de topes contractuales (*caps*) de tiendas ancla**, junto con provisiones mensuales y ajuste anual (*true-up*).
4. **Subsistema 4 — Obras, Marketing y Cobranza:** Gestión de permisos de obra nocturna, administración segregada del fondo colectivo de marketing, cálculo de intereses punitorios por mora y ejecución de garantías de caución.

![Modelo Sistémico TGS y Stack Tecnológico MallOps](diagramas/01_sistema_tgs_arquitectura.png)

### 1.3 Alineación con el Stack Tecnológico Mínimo y Herramientas Extras Adoptadas

En el diagnóstico preliminar (`docs-diagnostico-proyecto/solucion-taller-1.md`, sección 4.7) se mencionó inicialmente el uso referencial de Python/Pandas para módulos analíticos. Al incorporar la **Planificación Académica** oficial (página 13) y el criterio de equivalencias del baremo (página 14, ítem 2: *"Usa las herramientas tecnológicas solicitadas o equivalentes"*), el equipo formalizó la **arquitectura tecnológica completa por capa**, integrando el stack base de la cátedra junto con las herramientas extras adoptadas para el desarrollo SPA + Backend:

| Capa / Área | Stack Base Planificación | Herramientas Extras / Stack Ampliado en MallOps | Rol en la Arquitectura |
| :--- | :--- | :--- | :--- |
| **Frontend (SPA)** | Next.js, Tailwind CSS | **React 19 + TypeScript + Tailwind CSS 4 + Inertia.js v2 + Radix UI + Lucide** (Build: **Vite 6**) | Dashboard administrativo, plano interactivo *Tenant Mix*, vistas de locatario/auditor y simulador de liquidación con componentes accesibles. |
| **Bridge (SPA ↔ Backend)** | API Routes / RPC | **Inertia.js v2 + Ziggy** | Puente monolítico-reactivo sin fricción entre el backend y las vistas React con tipado de rutas Laravel. |
| **Backend** | Supabase / Node.js | **PHP 8.2 + Laravel 12** (**Eloquent ORM + Artisan + Tinker**) | APIs RESTful, lógica de dominio del motor de liquidación dual, prorrateo iterativo de *caps* y cálculo estadístico `Z-Score robusto`. |
| **Base de Datos** | PostgreSQL | **PostgreSQL** (prod/dev) + **SQLite** (tests TDD rápidos) | Persistencia transaccional **ACID** (`NUMERIC`), versionado contractual y tabla *Audit Trail* de solo inserción (`append-only`). |
| **Servidor Local** | Entorno Node local | **Laravel Herd** (dominio local `mallops.test`) | Servidor de desarrollo local optimizado para PHP 8.2 / Laravel 12 y pruebas de integración. |
| **Automatización** | n8n | **n8n** Workflows | Orquestación de disparadores (ingesta de Cierres Z, alertas de anomalías `|Z| > 3.0`, recordatorios de vencimiento y cierre mensual). |
| **Inteligencia Artificial** | IA a elección | Integración **IA** vía API (`n8n` / Laravel) | Resumen inteligente de anomalías para auditores de campo, asistencia en validación de reportes y monitoreo de consumo de *tokens*. |
| **Deploy y Repositorio** | Vercel, GitHub | **Vercel / Cloud Deploy** + **GitHub** | Despliegue público continuo, control de versiones, ramas de trabajo, Pull Requests y Tablero **Kanban** en GitHub Projects. |

```text
┌─────────────────────────────────────────────┐
│               FRONTEND (SPA)                │
│ React 19 + TypeScript + Tailwind CSS 4      │
│ Inertia.js v2 + Radix UI + Lucide           │
│ Build: Vite 6                               │
├─────────────────────────────────────────────┤
│                   BRIDGE                    │
│ Inertia.js + Ziggy                          │
├─────────────────────────────────────────────┤
│                   BACKEND                   │
│ PHP 8.2 + Laravel 12                        │
│ Eloquent ORM + Artisan + Tinker             │
├─────────────────────────────────────────────┤
│                BASE DE DATOS                │
│ PostgreSQL (prod/dev) + SQLite (tests)      │
├─────────────────────────────────────────────┤
│               SERVIDOR LOCAL                │
│ Laravel Herd (mallops.test)                 │
└─────────────────────────────────────────────┘
```

---

## Semana 2 — Fundamentos de Ingeniería de Software, Metodología Kanban y Product Backlog

### 2.1 Deuda Técnica, Crisis del Software y Enfoque Metodológico

En la operación real de un centro comercial, gestionar contratos mixtos y gastos comunes mediante hojas de cálculo aisladas reproduce los síntomas clásicos de la **crisis del software** (Pressman & Maxim, 9na ed.): errores silenciosos de redondeo, fórmulas frágiles cuando una tienda ancla cambia su *cap*, ausencia de historial auditable ante adendas retroactivas y pérdida de ingresos por falta de detección oportuna de subdeclaraciones.

Si dicha solución se implementara apresuradamente sin arquitectura desacoplada, control de versiones contractual ni idempotencia en el motor de facturación, se acumularía **deuda técnica** crítica (p. ej., cobros duplicados por reintentos de red o imposibilidad de recalcular períodos anteriores tras una indexación tardía).

#### Cuadro Comparativo: Cascada vs. Ágil (Kanban en MallOps)

| Criterio | Enfoque Tradicional (Cascada) | Enfoque Ágil Adoptado (Kanban en MallOps) |
| :--- | :--- | :--- |
| **Estabilidad de requisitos** | Asume reglas 100% fijas desde el inicio; un cambio en escalas o *caps* obliga a retroceder fases completas. | Permite incorporar ajustes de reglas (`D-01`..`D-10`) y excepciones contractuales en la cola priorizada sin esperar al cierre de una iteración rígida. |
| **Control del trabajo y cuellos de botella** | Sin visibilidad de carga en curso; los bloqueos se descubren al final de la fase. | **Límites WIP** estrictos por columna (*Listo ≤ 4*, *En Progreso ≤ 3*, *Validación ≤ 2*) que evitan sobrecarga en algoritmos críticos (`RN-06`, `RN-07`). |
| **Entrega de valor** | Todo el sistema se valida al final (alto riesgo en el cierre contable). | Flujo continuo (*pull*) con entregas incrementales verificables: I1 (Contratos + Motor Dual), I2 (Auditoría `Z-Score`), I3 (Prorrateo + *Caps*), I4 (Cobranza + Obras + Mkt). |
| **Alineación académica** | Incompatible con entregas semanales/quincenales de Aula Virtual. | Se sincroniza mediante **Hitos de Entrega Kanban** alineados con los cortes de la planificación (Hito 1 Sem 5, Hito 2 Sem 6–7, Hito 3 Sem 8–13). |

### 2.2 Sistema Kanban en MallOps (Tablero, Políticas Explícitas y Cadencias)

Siguiendo la definición metodológica de [Sustento Metodológico del proyecto.md](../docs-diagnostico-proyecto/Sustento%20Metodol%C3%B3gico%20del%20proyecto.md), **Kanban** organiza el flujo de trabajo de MallOps mediante visualización continua en GitHub Projects y restricción del Trabajo en Proceso (*WIP — Work In Progress*):

- **Columnas del Tablero y Límites WIP:**
  1. **Backlog (Cola sin límite):** Historias priorizadas pendientes de refinamiento.
  2. **Listo / Ready (`WIP Máx: 4`):** Tarjetas refinadas que cumplen el *DoR*, listas para ser haladas (*pull*) por el equipo.
  3. **En Progreso (`WIP Máx: 3`):** Historias activas en análisis, modelado o implementación.
  4. **Validación / Revisión (`WIP Máx: 2`):** Verificación cruzada de criterios *Given-When-Then*, diagramas y prototipo.
  5. **Completado / Done:** Entregables cerrados que cumplen el *DoD*.
- **Clases de Servicio:** **Expedite / Riesgo Técnico** (prioridad alta para reglas matemáticas críticas: canon dual `RN-01`, `Z-Score` `RN-06` y prorrateo iterativo `RN-07`) y **Estándar** (CRUDs administrativos, permisos y reportes).
- **Cadencias Kanban:** *Reunión diaria/frecuente frente al tablero* (desbloqueo de tarjetas atascadas), *Reposición semanal de cola* (selección de nuevas HUs según capacidad disponible), *Revisión de Hito* (cierre en Semanas 5, 6 y 11–13) y *Retrospectiva de flujo* (análisis de *Lead Time* y *Cycle Time*).

#### Políticas Explícitas: Definition of Ready (DoR) y Definition of Done (DoD)

| Criterio | Definition of Ready (DoR) — Política para entrar a *Listo* | Definition of Done (DoD) — Política para pasar a *Completado* |
| :--- | :--- | :--- |
| **Redacción y Formato** | Historia en formato *Como [rol] quiero [funcionalidad] para [beneficio]* con ID único y clase de servicio. | Implementación (o prototipo/modelo en Hito 1) revisada y trazada al repositorio GitHub. |
| **Reglas y Criterios** | Vinculada a reglas `RN` / decisiones `D` y con al menos 2 escenarios *Given-When-Then*. | Todos los escenarios *Given-When-Then* verificados sin ambigüedades ni regresiones. |
| **Estimación y Dependencias** | Estimada por el equipo con *Planning Poker* (Fibonacci), respetando el límite WIP y sin bloqueos abiertos. | Documentación actualizada (diagramas, esquema o README) y eventos críticos trazados al *Audit Trail*. |

### 2.3 Product Backlog Inicial y Estimación de Complejidad (*Planning Poker*)

Aunque Kanban gestiona el trabajo mediante flujo continuo, el equipo realizó una estimación relativa de complejidad con **Planning Poker** (escala Fibonacci `1, 2, 3, 5, 8, 13`) para balancear el tamaño de las tarjetas antes de ingresar al flujo y evitar que historias sobredimensionadas bloqueen las columnas con límite WIP, tomando `HU-01` (`5 SP`) como referencia base.

| ID | Épica / Subsistema | Historia de Usuario (Resumen) | Prioridad (MoSCoW) | Complejidad (SP) | Reglas Asociadas | Hito de Flujo |
| :--- | :--- | :--- | :---: | :---: | :--- | :---: |
| **HU-01** | S1: Locales y Contratos | Como gestor comercial quiero registrar locales con su superficie, nivel y rubro en el plano *Tenant Mix* para gestionar la ocupación y coeficientes base. | Must Have | **5** | `RN-08` | **Hito 1 (Sem 1–5)** |
| **HU-02** | S1: Locales y Contratos | Como gestor comercial quiero crear contratos con VMA, porcentaje variable (fijo o por tramos), período de gracia y bandera `es_ancla` con versionado para asegurar histórico legal. | Must Have | **8** | `RN-01`, `RN-02`, `RN-15` | **Hito 1 (Sem 1–5)** |
| **HU-03** | S1: Locales y Contratos | Como gestor comercial quiero registrar adendas contractuales e indexaciones del VMA con vigencia por fecha para habilitar notas retroactivas. | Should Have | **5** | `RN-03`, `RN-15` | Hito 2 (Sem 6–7) |
| **HU-04** | S1: Locales y Contratos | Como gestor comercial quiero modelar llaves de ingreso pagaderas en cuotas para controlar pagos iniciales de incorporación. | Could Have | **3** | Cobertura 5.7 | Hito 3 (Sem 8–13) |
| **HU-05** | S2: Auditoría de Ventas | Como encargado de locatario/sistema quiero cargar Cierres Z diarios (CSV/XML) y liquidaciones POS depurando impuestos y devoluciones para obtener las ventas netas computables. | Must Have | **5** | `RN-05` | **Hito 1 (Sem 1–5)** |
| **HU-06** | S2: Auditoría de Ventas | Como auditor quiero que el sistema calcule el `Z-Score robusto` por rubro y flujo peatonal marcando locales con `|Z| > 3.0` para priorizar inspecciones de campo. | Must Have | **5** | `RN-06` | **Hito 1 (Sem 1–5)** |
| **HU-07** | S2: Auditoría de Ventas | Como auditor de campo quiero registrar resultados de punto fijo y compra misteriosa aplicando multas y disparando recálculo de ventas omitidas para recuperar ingresos. | Should Have | **8** | `RN-04`, `RN-06` | Hito 2 (Sem 6–7) |
| **HU-08** | S3: Liquidación y Expensas | Como contador quiero ejecutar el motor de liquidación mensual calculando el canon dual `MAX(VMA, RentaVar)` y el prorrateo iterativo de expensas con redistribución de *caps* de tiendas ancla de forma idempotente. | Must Have | **8** | `RN-01`, `RN-07`, `RN-13` | **Hito 1 (Sem 1–5)** |
| **HU-09** | S3: Liquidación y Expensas | Como contador quiero recibir alertas y bloqueo de emisión cuando el prorrateo de *caps* no converja en `N` iteraciones para decidir el ajuste manual. | Must Have | **5** | `RN-07` (`D-06`) | Hito 2 (Sem 6–7) |
| **HU-10** | S3: Liquidación y Expensas | Como contador quiero emitir liquidaciones provisorias mensuales y generar notas de débito/crédito en el *true-up* anual para conciliar gastos reales. | Should Have | **8** | `RN-09`, `RN-03` | Hito 2 (Sem 6–7) |
| **HU-11** | S4: Obras, Mkt y Cobranza | Como administrador quiero calcular intereses punitorios simples diarios sobre saldos vencidos para gestionar la mora. | Should Have | **5** | `RN-10` | Hito 2 (Sem 6–7) |
| **HU-12** | S4: Obras, Mkt y Cobranza | Como administrador quiero gestionar garantías de caución y ejecutarlas automáticamente al superar el umbral de mora para resguardar la cobranza. | Should Have | **5** | `RN-11` | Hito 3 (Sem 8–13) |
| **HU-13** | S4: Obras, Mkt y Cobranza | Como administrador quiero administrar el fondo colectivo de marketing con rendición descargable y vista por locatario para garantizar transparencia. | Could Have | **5** | `RN-12` (`D-07`, `D-08`) | Hito 3 (Sem 8–13) |
| **HU-14** | S4: Obras, Mkt y Cobranza | Como locatario/gestor quiero solicitar y aprobar permisos de obra nocturna para remodelación de vidrieras para controlar intervenciones fuera de horario. | Could Have | **3** | Cobertura 5.7 | Hito 3 (Sem 8–13) |
| **HU-15** | Transversal (Calidad/Audit) | Como administrador financiero quiero que todo cambio contractual, cálculo o nota quede en un *Audit Trail* inmutable (`append-only`) con precisión contable para garantizar validez jurídica. | Must Have | **3** | `RN-14`, `RN-16` | **Hito 1 (Sem 1–5)** |
| **HU-16** | Transversal (Automatización/IA) | Como equipo de operaciones quiero flujos automáticos en `n8n` con resumen IA de anomalías y seguimiento de tokens para acelerar la respuesta operativa. | Should Have | **8** | Baremo Ítems 3–6, 10 | Hito 2 (Sem 6–7) |
| **TOTAL** | **Backlog Completo** | **16 Historias de Usuario** | — | **89 SP** | `RN-01`..`RN-16` | **3 Hitos** |

### 2.4 Flujo Inicial del Tablero Kanban (Hito 1) y Métricas de Flujo

- **Ventana del Hito 1:** Semanas 1 a 5 (corte de revisión en Semana 5, equivalente al *Cierre Sprint 1* del aula virtual).
- **Tarjetas completadas en Hito 1:** `6` historias núcleo (`HU-01`, `HU-02`, `HU-05`, `HU-06`, `HU-08`, `HU-15`) = **`34` SP** en artefactos de especificación, modelado UML y prototipo UI/UX.
- **Métricas Kanban registradas:** *Throughput* promedio de **`1.5` HUs/semana** (`6` HUs en 4 semanas activas de flujo), *Cycle Time* promedio (`Ready → Done`) de **`1.2` semanas/HU** y cumplimiento del **100% de los límites WIP** sin acumulación en validación.

![Tablero Kanban, Límites WIP y Diagrama de Flujo Acumulado](diagramas/02_kanban_flujo_tablero.png)

---

## Semana 3 — Elicitación, Requisitos Funcionales/No Funcionales y Especificación Given-When-Then

### 3.1 Proceso de Elicitación y Cierre de Decisiones de Negocio

Siguiendo el marco de siete actividades de **Pressman & Maxim (9na ed.)** (*Concepción, Indagación/Elicitación, Elaboración, Negociación, Especificación, Validación y Administración*), complementado con **Kendall & Kendall (8va ed.)** y **ISO/IEC/IEEE 42010:2022**, el equipo ejecutó:

1. **Análisis documental (método discreto):** Descomposición del enunciado del Problema #42 y construcción del glosario de **22 términos** del dominio inmobiliario, contable e ingenieril respaldados por **22 fuentes citables (`F-01`..`F-22`)** en [Desglose del problema.md](../docs-diagnostico-proyecto/Desglose%20del%20problema.md).
2. **Talleres JAD simulados (método interactivo):** Simulación de mesas de trabajo entre Gerencia/Finanzas, Leasing, Auditores y Locatarios para resolver conflictos de criterio y cerrar las **10 decisiones de negocio (`D-01`..`D-10`)** y **5 riesgos/supuestos (`R-01`..`R-05`)**.

#### Resumen de Decisiones de Negocio Cerradas (`D-01`..`D-10`)

| ID | Decisión Adoptada | Impacto Directo en Requisitos |
| :---: | :--- | :--- |
| **D-01** | Canon dual `MAX(VMA, Ventas × %)` (equivalente a `VMA + MAX(0, Ventas × % − VMA)`). | Evita doble cobro del tramo base (`RN-01`). |
| **D-02** | Porcentajes escalonados aplicados **por tramos sobre el excedente** marginal. | Elimina saltos abruptos al cambiar de escala (`RN-02`). |
| **D-03** | Ante ventas omitidas comprobadas: **rehacer liquidación + aplicar multa contractual**. | Recupera el ingreso real y sanciona el fraude (`RN-04`). |
| **D-04** | Atributo explícito booleano `es_ancla` en el contrato (en vez de inferirlo por m²). | Habilita excepciones contractuales reales (`RN-07`). |
| **D-05** | Redistribución **iterativa hasta convergencia** (`|Δ| < tolerancia`) para excedentes de *caps*. | Garantiza que ningún local con tope lo supere tras redistribuir (`RN-07`). |
| **D-06** | Si el algoritmo no converge en `N` iteraciones: **cortar, congelar estado y emitir alerta manual**. | Previene bucles infinitos o facturaciones inválidas (`RN-07`). |
| **D-07** | Fondo de promoción **configurable** como `% de ventas + tarifa fija por m²` (cualquiera puede ser `0`). | Cubre todos los esquemas contractuales sin refactorizar (`RN-12`). |
| **D-08** | Rendición del fondo mediante **reporte descargable y vista individual por locatario**. | Transparencia auditable para ambas partes (`RN-12`). |
| **D-09** | Liquidación mensual **provisional con ajuste anual (*true-up*)** contra gastos reales. | Evita reliquidaciones masivas cada mes (`RN-09`). |
| **D-10** | Indexación publicada a destiempo genera **nota de débito/crédito retroactiva** al período origen. | Preserva integridad contable de períodos cerrados (`RN-03`). |

### 3.2 Catálogo de Requisitos Funcionales (`RF-01`..`RF-18`)

| ID | Subsistema | Requerimiento Funcional | Regla / Decisión |
| :--- | :--- | :--- | :--- |
| **RF-01** | S1: Locales | Registrar, consultar y actualizar locales comerciales con código en plano, superficie (`m²`), nivel/ubicación, factores correctores y estado (`Vacante`, `Ocupado`, `En Obra`). | `RN-08` |
| **RF-02** | S1: Locales | Visualizar el plano interactivo de ocupación (*Tenant Mix*) clasificado por rubro y estado contractual. | Alcance S1 |
| **RF-03** | S1: Contratos | Crear contratos de locación asociando local, locatario, bandera `es_ancla`, `VMA`, porcentaje por rubro o tramos marginales, tope `cap_expensas`, período de gracia y vigencia. | `RN-01`, `RN-02`, `D-04` |
| **RF-04** | S1: Contratos | Versionar contratos ante adendas, novaciones o escalonamientos anuales del VMA (inflación/moneda dura) sin sobrescribir versiones históricas. | `RN-03`, `RN-15` |
| **RF-05** | S1: Contratos | Gestionar el plan de cuotas para llaves de ingreso y su integración con la cuenta corriente del locatario. | Cobertura 5.7 |
| **RF-06** | S2: Ventas | Importar Cierres Z diarios (CSV/XML) y liquidaciones POS calculando automáticamente ventas netas computables (`Brutas − IVA − Devoluciones − Anulaciones − Consumos + Click & Collect`). | `RN-05` |
| **RF-07** | S2: Auditoría | Ejecutar cálculo de `Z-Score robusto` (Mediana + MAD) comparando ventas/m² por rubro y flujo peatonal, marcando sospechosos cuando `|Z| > umbral` (por defecto `3.0`). | `RN-06` |
| **RF-08** | S2: Auditoría | Generar automáticamente órdenes de auditoría de campo (*Punto Fijo* / *Compra Misteriosa*) y disparar notificaciones vía `n8n` con resumen generado por IA. | `RN-06`, Baremo 5 |
| **RF-09** | S2: Auditoría | Registrar hallazgos de auditoría, recalcular `V_final = V_declarada + V_omitida`, re-emitir diferencia de renta variable y aplicar multa contractual (`MAX(fija, tasa × V_omitida)`). | `RN-04`, `D-03` |
| **RF-10** | S3: Liquidación | Calcular mensualmente el canon dual `MAX(VMA_vigente, Renta_Variable)` (aplicando canon `0` durante período de gracia y excluyendo locales vacantes). | `RN-01`, `RN-02` |
| **RF-11** | S3: Expensas | Registrar gastos comunes ordinarios y extraordinarios del período y calcular el coeficiente compuesto normalizado `Cᵢ` (`Σ Cᵢ = 1`) por local. | `RN-08` |
| **RF-12** | S3: Expensas | Ejecutar el algoritmo de prorrateo iterativo de expensas redistribuyendo excedentes de locales con `cap` hasta convergencia (`|Δ| < $0.01`), o congelar y alertar si alcanza `N` iteraciones sin converger. | `RN-07`, `D-05`, `D-06` |
| **RF-13** | S3: Liquidación | Garantizar la idempotencia del cierre mensual mediante clave `(contrato, período, versión_contrato, hash_insumos)` para impedir duplicidad de cargos. | `RN-13` |
| **RF-14** | S3: Ajustes | Emitir notas de débito/crédito retroactivas por indexación tardía del VMA o por conciliación anual *True-Up* (`Gasto_Real − Σ Provisiones`). | `RN-03`, `RN-09`, `D-09`, `D-10` |
| **RF-15** | S4: Marketing | Calcular aportes al fondo colectivo de marketing (`% × V + tarifa_fija × m²`) en cuenta segregada y generar rendición descargable y vista por locatario. | `RN-12`, `D-07`, `D-08` |
| **RF-16** | S4: Cobranza | Calcular intereses punitorios diarios simples sobre saldos vencidos (`Monto × Tasa_Diaria × Días_Retraso`) y gestionar alertas de morosidad. | `RN-10` |
| **RF-17** | S4: Garantías | Registrar garantías de caución, monitorear su vencimiento y ejecutarlas por `deuda + intereses + multas` cuando la mora supere el umbral configurado. | `RN-11` |
| **RF-18** | S4: Obras / Audit | Gestionar solicitudes/permisos de obra nocturna y registrar toda operación crítica en el *Audit Trail* inmutable de solo lectura. | `RN-14`, Cobertura 5.7 |

### 3.3 Catálogo de Requisitos No Funcionales (`RNF-01`..`RNF-10`)

| ID | Categoría (ISO 25010 / 42010) | Requerimiento No Funcional (Métrico y Verificable) | Preocupación Stakeholder |
| :--- | :--- | :--- | :--- |
| **RNF-01** | Exactitud / Integridad | Almacenamiento de importes monetarios en `NUMERIC(14,2)` y tasas/coeficientes en `NUMERIC(8,4)` aplicando redondeo bancario (*half-to-even*) únicamente al emitir la liquidación (`RN-16`). | Finanzas |
| **RNF-02** | Auditabilidad | Toda creación, modificación, recálculo, nota o ejecución de garantía debe persistirse en un *Audit Trail* estrictamente `append-only` (sin `UPDATE`/`DELETE` permitidos a nivel de rol de aplicación) con marca temporal UTC, actor, valor anterior y valor nuevo (`RN-14`). | Finanzas y Auditores |
| **RNF-03** | Consistencia Transaccional | Las corridas de liquidación y emisión de notas deben ejecutarse bajo transacciones PostgreSQL ACID (`SERIALIZABLE` o bloqueo optimista por versión) garantizando idempotencia total (`RN-13`). | Finanzas |
| **RNF-04** | Rendimiento | El motor de liquidación dual y prorrateo iterativo debe procesar un centro comercial de hasta `250` locales en `< 5` segundos y las consultas de dashboard responder en `< 1.5` segundos (p95). | Operaciones |
| **RNF-05** | Disponibilidad y Desacoplamiento | El procesamiento masivo de Cierres Z, detección `Z-Score` y alertas `n8n` debe ejecutarse de forma asíncrona sin bloquear la interfaz web ni los envíos de auditores en campo. | Auditores |
| **RNF-06** | Seguridad y Control de Acceso | Autenticación robusta con control de acceso basado en roles (RBAC: *Admin/Finanzas*, *Leasing*, *Auditor*, *Locatario*), cifrado TLS en tránsito y separación estricta de secretos en variables de entorno (`.env`). | Todos |
| **RNF-07** | Modificabilidad | Arquitectura en capas con bajo acoplamiento entre presentación (`React 19 / Inertia.js v2`), motor de reglas de negocio (`Laravel 12 / PHP 8.2`) y datos (`PostgreSQL / Eloquent ORM`), permitiendo agregar nuevos rubros o fórmulas sin tocar la UI. | Leasing y Dev |
| **RNF-08** | Tolerancia a Fallos (n8n/IA) | Si un webhook de `n8n` o servicio de IA falla o recibe un payload vacío/malformado, el sistema debe capturar la excepción, registrar el error y mantener operativo el flujo contable principal sin corrupción de datos. | Baremo Ítem 7 |
| **RNF-09** | Observabilidad de IA | Registrar en bitácora el consumo de *tokens* (`prompt_tokens`, `completion_tokens`, modelo y costo estimado) por cada invocación de IA para permitir auditoría y optimización. | Baremo Ítem 10 |
| **RNF-10** | Portabilidad y Despliegue | Entorno contenerizable con Docker/Docker Compose para desarrollo/pruebas y desplegable en nube pública (Vercel + Supabase/PostgreSQL) con variables de entorno seguras. | DevOps / Cátedra |

### 3.4 Especificación de Criterios de Aceptación (*Given-When-Then*)

A continuación se documentan los criterios de aceptación formales en sintaxis **Given-When-Then (GWT)** para los escenarios críticos del negocio:

```gherkin
Escenario GWT-01: Cálculo de Canon Dual (VMA vs. Renta Variable) [RF-10, RN-01]
  Dado un contrato activo en el Local "L-03" (Joyería) con VMA vigente = $1,000.00 y tasa = 9% (0.09)
  Y que el local no se encuentra en período de gracia
  Cuando el motor procesa el cierre con Ventas Netas Auditadas = $20,000.00
  Entonces calcula Renta Variable = $1,800.00
  Y asigna Canon Mensual = MAX($1,000.00, $1,800.00) = $1,800.00 (sin sumar el VMA dos veces).

Escenario GWT-02: Local en Período de Gracia por Remodelación [RF-03, RF-10, RN-01]
  Dado un contrato activo en el Local "L-04" con período de gracia vigente hasta "2026-11-30"
  Cuando se ejecuta la liquidación del período "2026-11"
  Entonces el Canon Mensual calculado debe ser $0.00
  Y las expensas comunes se prorratean según lo estipulado contractualmente.

Escenario GWT-03: Renta Variable Escalonada Marginal por Tramos [RF-10, RN-02]
  Dado un contrato con tramos marginales: [0, $10,000] al 4% y (>$10,000] al 6%
  Cuando las Ventas Netas Auditadas del mes son $15,000.00
  Entonces la Renta Variable es ($10,000 * 0.04) + ($5,000 * 0.06) = $400.00 + $300.00 = $700.00.

Escenario GWT-04: Detección Estadística con Z-Score Robusto y Disparo de Auditoría [RF-07, RF-08, RN-06]
  Dado el rubro "Joyería" cuya mediana de ventas/m² es $520.00 y MAD = $70.00
  Cuando el Local "L-03" declara ventas equivalentes a $170.00/m²
  Entonces el motor calcula Z_robusto = 0.6745 * (170 - 520) / 70 = -3.3725
  Y dado que |-3.3725| > 3.0, marca el local como "Sospechoso"
  Y crea una Orden de Auditoría enviando alerta vía n8n con resumen IA al Auditor de Campo.

Escenario GWT-05: Recálculo ante Ventas Omitidas Confirmadas en Auditoría [RF-09, RN-04]
  Dado un período cerrado inicialmente con Ventas Declaradas = $10,000.00 (tasa 9%, VMA $1,000.00)
  Cuando el Auditor confirma Ventas Omitidas = $5,000.00 mediante Compra Misteriosa
  Entonces el sistema recalcula V_final = $15,000.00 (Canon = $1,350.00, diferencia = $350.00)
  Y genera adicionalmente la Multa Contractual configurada (sin reemplazar los $350.00 omitidos)
  Y registra el evento completo en el Audit Trail inmutable.

Escenario GWT-06: Prorrateo Iterativo con Redistribución de Caps (Convergencia) [RF-12, RN-07]
  Dado un Gasto Común Total G = $25,000.00 y 4 locales donde "L-01" (Ancla) tiene cap = $5,000.00
  Y su asignación inicial por coeficiente es $6,800.00 (excedente = $1,800.00)
  Cuando el motor ejecuta el prorrateo iterativo
  Entonces fija "L-01" en $5,000.00 y redistribuye los $1,800.00 proporcionalmente entre los locales sin tope
  Y al verificar que ningún otro local excede su cap, converge asegurando Suma(E_i) = $25,000.00.

Escenario GWT-07: No Convergencia en Prorrateo de Caps [RF-12, RN-07, D-06]
  Dado un período donde la suma de caps de todos los locales es menor al gasto total G (Suma(cap_i) < G)
  Cuando el algoritmo alcanza el límite máximo de N iteraciones sin converger
  Entonces congela el último estado calculado, bloquea la emisión definitiva de la liquidación
  Y dispara una alerta crítica para resolución manual del departamento de Finanzas.

Escenario GWT-08: Idempotencia del Motor de Liquidación [RF-13, RN-13]
  Dado que ya existe una corrida cerrada para (contrato, período="2026-11", versión=1, hash_insumos="8f9c2a")
  Cuando Finanzas o el scheduler n8n reintenta la ejecución del cierre con los mismos parámetros
  Entonces el motor retorna la liquidación existente sin duplicar cargos ni asientos contables.

Escenario GWT-09: Indexación Tardía del VMA y Nota Retroactiva [RF-04, RF-14, RN-03, RN-15]
  Dado un período "2026-10" ya cerrado con VMA provisorio = $1,000.00
  Cuando en noviembre se publica el índice oficial que eleva el VMA vigente de octubre a $1,080.00
  Entonces el sistema crea la nueva ContratoVersion sin sobrescribir la anterior
  Y emite una Nota de Débito retroactiva por $80.00 vinculada al período origen "2026-10" en el Audit Trail.
```

### 3.5 Matriz de Trazabilidad Completa (Requisitos ↔ HUs ↔ Reglas ↔ Criterios ↔ Pruebas Futuras)

| RF / RNF | Historia de Usuario | Regla(s) de Negocio | Decisión | Escenario GWT | Módulo / Prueba Planificada (Hito 2) |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `RF-01`, `RF-02` | `HU-01` | `RN-08` | — | `GWT-06` | `LocalService` / Test normalización `ΣCᵢ = 1` |
| `RF-03`, `RF-04` | `HU-02`, `HU-03` | `RN-01`, `RN-02`, `RN-03`, `RN-15` | `D-01`, `D-02`, `D-04`, `D-10` | `GWT-01`, `GWT-02`, `GWT-09` | `ContratoService` / Test vigencia histórica y adendas |
| `RF-06` | `HU-05` | `RN-05` | — | `GWT-04` | `VentasParserService` / Test exclusión IVA y devoluciones |
| `RF-07`, `RF-08`, `RF-09` | `HU-06`, `HU-07` | `RN-04`, `RN-06` | `D-03` | `GWT-04`, `GWT-05` | `AnomalyDetector` / Test `Z-Score` y recálculo + multa |
| `RF-10`, `RF-11`, `RF-12` | `HU-08`, `HU-09` | `RN-01`, `RN-07`, `RN-08` | `D-01`, `D-05`, `D-06` | `GWT-01`, `GWT-03`, `GWT-06`, `GWT-07` | `LiquidacionEngine` / Test dual y convergencia de *caps* |
| `RF-13`, `RNF-02`, `RNF-03` | `HU-15` | `RN-13`, `RN-14`, `RN-16` | — | `GWT-08` | `AuditTrailRepo` / Test idempotencia y `append-only` |
| `RF-14`, `RF-15`, `RF-16`, `RF-17` | `HU-10`..`HU-13` | `RN-09`, `RN-10`, `RN-11`, `RN-12` | `D-07`..`D-09` | `GWT-09` | `CobranzaService` / Test punitorios simples y caución |

---

## Semana 4 — Modelado UML I: Casos de Uso y Diagramas de Actividades

En la **Semana 4** se completó el **Entregable de Modelado Funcional** (Unidad 2: Requisitos), traduciendo los requisitos funcionales a modelos de interacción y comportamiento (Sommerville, Cap. 5).

### 4.1 Diagrama de Casos de Uso General (`CU-01`..`CU-11`)

El sistema interactúa con cuatro actores humanos (*Gestor Comercial / Leasing*, *Encargado de Locatario*, *Auditor de Campo* y *Contador / Finanzas*) y un actor automatizado (*n8n / Motor IA & Scheduler*).

![Diagrama de Casos de Uso General de MallOps — Visual Paradigm CE](diagramas/vp/01_Casos_de_Uso_General.png)

#### Especificación de Casos de Uso Críticos

| Elemento | `CU-05: Evaluar Anomalías (Z-Score Robusto)` | `CU-08: Ejecutar Liquidación Dual y Prorrateo de Caps` |
| :--- | :--- | :--- |
| **Actores** | Encargado de Locatario (dispara vía `CU-04`), n8n/IA, Auditor de Campo | Contador / Finanzas, n8n Scheduler |
| **Precondiciones** | Cierres Z depurados (`RN-05`) y mediana/MAD histórica del rubro disponible. | Contratos vigentes con versión activa, ventas validadas y gasto común `G` cargado. |
| **Flujo Principal** | 1. Calcular ventas/m² de cada local.<br>2. Obtener `Mediana` y `MAD` del rubro.<br>3. Computar `Z_robusto = 0.6745 × (xᵢ − Mediana) / MAD`.<br>4. Si `|Z| > 3.0`, crear `OrdenAuditoria` y notificar vía `n8n` + resumen IA. | 1. Verificar clave idempotente `(contrato, período, versión, hash)`.<br>2. Calcular canon dual `MAX(VMA, RentaVar)` (`RN-01/02`).<br>3. Ejecutar prorrateo iterativo de *caps* (`RN-07`).<br>4. Persistir liquidación en transacción ACID y registrar en *Audit Trail*. |
| **Flujos Alternos / Excepciones** | • Si `MAD = 0` (datos constantes en el rubro), aplicar regla de respaldo por desviación porcentual del promedio y flujo peatonal.<br>• Si el auditor confirma fraude, dispara `RN-04` (recálculo + multa). | • Si ya existe corrida con igual hash, retorna resultado previo (`RN-13`).<br>• Si alcanza `N_max` iteraciones sin converger (`D-06`), congela estado, bloquea emisión definitiva y emite alerta crítica. |
| **Postcondiciones** | Estado de riesgo actualizado; orden de inspección en cola si `|Z| > 3.0`. | Liquidación generada en estado `Provisoria` o `Emitida`, con respaldo inmutable en *Audit Trail*. |

### 4.2 Diagramas de Actividades de Procesos de Negocio Clave

#### A. Ciclo Mensual de Negocio End-to-End (4 Subsistemas)

El siguiente diagrama de actividades UML 2.5 integra el flujo completo del período mensual entre los cuatro subsistemas de **MallOps**, incorporando barras de bifurcación paralela (*fork/join*) para el despacho simultáneo de notificaciones `n8n + IA`, registro inmutable en *Audit Trail* y gestión de cobranza/caución.

![Diagrama de Actividades Ciclo Mensual End-to-End — Visual Paradigm CE](diagramas/vp/04_Actividad_Ciclo_Mensual_E2E.png)

#### B. Algoritmo Iterativo de Prorrateo de Expensas con Topes (*Caps*) — `RN-07`

Este diagrama modela la lógica de punto fijo convergente que resuelve la redistribución proporcional del diferencial no cubierto por tiendas ancla (`D-04`, `D-05`, `D-06`), protegiendo al sistema frente al caso borde donde `Σ capᵢ < G`.

![Diagrama de Actividades Prorrateo Iterativo de Caps — Visual Paradigm CE](diagramas/vp/02_Actividad_Prorrateo_Caps.png)

#### C. Flujo de Detección Estadística (`Z-Score Robusto`) y Auditoría en Campo — `RN-04`, `RN-05`, `RN-06`

El diagrama con carriles de responsabilidad (*swimlanes*) muestra la coordinación entre el locatario, el motor automático en **Laravel 12 + n8n** y el auditor de campo durante las inspecciones de *punto fijo* o *compra misteriosa*.

![Diagrama de Actividades Auditoría y Z-Score — Visual Paradigm CE](diagramas/vp/03_Actividad_Auditoria_ZScore.png)

---

## Semana 5 — Modelado UML II (Clases y Secuencia) y Cierre del Hito 1 (Kanban)

### 5.1 Diagrama de Clases del Dominio (`MallOps`)

En la **Semana 5** se construyó el modelo estructural del dominio orientado a objetos aplicando **Kendall & Kendall** y **Sommerville (Cap. 5)**. La separación entre `Contrato` y `ContratoVersion` materializa el control de versiones histórico (`RN-15`), mientras que `LiquidacionMensual.hashInsumos` y `AuditTrailEntry` garantizan idempotencia (`RN-13`) e inmutabilidad (`RN-14`).

![Diagrama de Clases del Dominio MallOps — Visual Paradigm CE](diagramas/vp/05_Clases_Dominio_MallOps.png)

### 5.2 Diagramas de Secuencia (UML 2.5)

#### A. Motor de Liquidación Dual Idempotente

El diagrama de secuencia siguiente detalla la interacción temporal entre el usuario financiero, el frontend **React 19 + Inertia.js v2**, el backend **Laravel 12 / Ziggy**, el **Motor de Liquidación**, **PostgreSQL (Eloquent ACID)** y el bus **AuditTrail / n8n** durante el cierre mensual (`RN-01`, `RN-07`, `RN-13`, `RN-14`), mediante fragmentos combinados `alt` y `loop`.

![Diagrama de Secuencia Motor de Liquidación Idempotente — Visual Paradigm CE](diagramas/vp/06_Secuencia_Liquidacion_Dual.png)

#### B. Ingesta de Cierre Z, Detección `Z-Score` y Flujo `n8n` + IA

Este diagrama modela la validación de ventas netas (`RN-05`), la evaluación estadística (`RN-06`) y el disparo asíncrono hacia `n8n` e IA (con registro de *tokens* y generación de `OrdenAuditoria` + `AuditTrailEntry`) cuando `|Z_robusto| > 3.0`.

![Diagrama de Secuencia Ingesta Cierre Z y Flujo n8n IA — Visual Paradigm CE](diagramas/vp/07_Secuencia_Auditoria_n8n_IA.png)

#### Flujos Secundarios Documentados en Semana 5

- **Secuencia de Adenda Contractual y Nota Retroactiva:** `Leasing → ContratoService` inserta una nueva `ContratoVersion` sin mutar la anterior; si la vigencia afecta un período ya cerrado (`RN-03`, `RN-15`), calcula el diferencial `(VMA_nuevo − VMA_provisorio)` y genera una `NotaAjuste` trazada en `AuditTrailEntry`.

### 5.3 Cierre del Hito 1 (Flujo Kanban) — Demostración del Prototipo Inicial UI/UX y Reposición de Backlog

#### Estado Real del Repositorio al Cierre de la Semana 5

Con transparencia técnica sobre el estado actual del repositorio `Fabsnssa/MallOps-for-shopping-malls`:

- **Completado al cierre de Semana 5 (Semanas 1–5):** Documentación integral de diagnóstico y análisis (`docs-diagnostico-proyecto/`), transcripción formal de la planificación (`docs/planificacion-academica.md`), tablero Kanban con límites WIP y backlog estimado (`16` HUs / `89` SP), matriz de requisitos y criterios *Given-When-Then*, proyecto UML 2.5 en **Visual Paradigm Community Edition 18.1** ([MallOps_UML.vpp](diagramas/MallOps_UML.vpp) con `7` diagramas exportados en `docs/diagramas/vp/` + [documento-diagramas.md](documento-diagramas.md)), diseño del prototipo inicial UI/UX y este informe consolidado en formatos `.md` y `.docx`.
- **Pendiente de codificación (en cola *Listo / Ready* para Hito 2 — Semanas 6 y 7):** Inicialización del proyecto en **Laravel Herd (`mallops.test`)** con **Laravel 12 (PHP 8.2)** + **React 19 / TypeScript / Tailwind CSS 4 / Inertia.js v2 / Radix UI / Lucide / Vite 6**, creación de migraciones y modelos **Eloquent ORM** sobre **PostgreSQL** (`SQLite` para suite de tests TDD), endpoints documentados en **OpenAPI/Swagger** con rutas **Ziggy**, pruebas unitarias del motor dual/prorrateo y despliegue de workflows en **n8n** y entorno Cloud.

#### Prototipo Inicial UI/UX (Maquetas React 19 + Tailwind CSS 4 + Radix UI)

Para la demostración del **Cierre del Hito 1** (equivalente al *Cierre Sprint 1* del aula virtual), se diseñaron las dos vistas núcleo del prototipo inicial siguiendo el sistema de diseño **React 19 + TypeScript + Tailwind CSS 4 + Radix UI + Lucide**:

1. **Vista 1 — Dashboard Ejecutivo y Plano Interactivo *Tenant Mix*:** Tarjetas KPI de ocupación (`94.2%`), VMA acumulado mensual y alertas `|Z| > 3.0`; cuadrícula espacial interactiva por local/rubro (diferenciando tiendas ancla con *cap*, locales en período de gracia, vacantes y alertas rojas de sospecha) y tabla de contratos versionados.
2. **Vista 2 — Simulador de Liquidación Dual, Prorrateo Iterativo y Panel `Z-Score` + `n8n`:** Tabla de cálculo en vivo mostrando `VMA` vs. `% × Ventas`, canon dual resultante, convergencia iterativa del excedente de *cap* redistribuido (`$1,800.00` en `3` iteraciones), tarjeta de alerta estadística con recomendación generada por IA vía `n8n` y visor del *Audit Trail* inmutable.

![Prototipo Inicial UI/UX MallOps Cierre Hito 1](diagramas/08_prototipo_ui_wireframes.png)

#### Revisión y Retrospectiva de Flujo Kanban (Hito 1)

| Aspecto | Balance al Cierre de Semana 5 |
| :--- | :--- |
| **Logros (Revisión de Flujo)** | `6 / 6` tarjetas comprometidas para el Hito 1 (`34 SP`) completadas en especificaciones, UML I/II y prototipo UI/UX; 100% de las reglas de cálculo crítico (`RN-01`..`RN-16`) cerradas sin ambigüedades matemáticas y sin violar límites WIP. |
| **Reposición de Cola para Hito 2 (Sem 6–7)** | Se halan (*pull*) a *Listo (Ready)* respetando el `WIP ≤ 4`: (1) Arquitectura en capas + SOLID y esquema PostgreSQL/Eloquent (`HU-03`, `HU-01`, `HU-02`); (2) APIs RESTful + OpenAPI y motor de liquidación/prorrateo con TDD (`HU-08`, `HU-09`); (3) Ingesta CSV, `Z-Score` y automatización `n8n` + IA (`HU-07`, `HU-16`). |
| **Acciones de Mejora (Retrospectiva)** | Mantener la trazabilidad directa `RF ↔ RN ↔ GWT ↔ Test` desde el primer commit en Laravel/React, vigilar el *Cycle Time* de tarjetas de `8 SP` dividiéndolas en subtareas técnicas, y registrar desde Hito 2 la bitácora de consumo de *tokens* de IA requerida por el baremo final (ítem 10). |

---

## Referencias Metodológicas y del Dominio

1. **Pressman, R. S., & Maxim, B. R.** *Ingeniería de Software: Un enfoque práctico* (9na ed.). McGraw-Hill. *(Marco de 7 actividades de requisitos y procesos ágiles; planificación base 7ma ed., 2023).*
2. **Sommerville, I.** (2016). *Software Engineering* (10ma ed.). Pearson. *(Ingeniería de requisitos, modelado UML de sistemas y patrones arquitectónicos).*
3. **Kendall, K. E., & Kendall, J. E.** (2011). *Análisis y diseño de sistemas* (8va ed.). Pearson. *(Teoría General de Sistemas, métodos JAD/documentales y ciclo de vida SDLC).*
4. **ISO/IEC/IEEE 42010:2022.** *Software, systems and enterprise — Architecture description.* *(Ontología de Stakeholders, Concerns, Viewpoints y Views).*
5. **Fuentes del Dominio (`F-01`..`F-18`):** Bellhaven Real Estate (2024), ICSC (2023), Ley de Regulación del Arrendamiento Inmobiliario para el Uso Comercial (Gaceta Oficial N° 40.418, 2014), SENIAT (2020), SUDEBAN (2023), Brueggeman & Fisher (2011), Burden & Faires (2010), Leys et al. (2013), Newman (2015), Anderson (2020) y Evans (2003), detalladas en [Desglose del problema.md](../docs-diagnostico-proyecto/Desglose%20del%20problema.md#L613-L640).
