# MallOps: Plataforma integral para la administración de Centros Comerciales (Shopping Malls), Renta Variable por Ventas y Gastos Comunes Ponderados

**Asignatura:** Ingeniería de Software I (`14722636`) — Sección `2026-2`  
**Universidad:** Universidad Nacional Experimental de Guayana (UNEG)  
**Docente:** Ing. Dubraska Roca  
**Proyecto Asignado:** Problema #42 — *Sistema inmobiliario comercial y de auditoría de ingresos*

---

## Documentación del Repositorio

### Planificación e Informes de Avance
- [Planificación Académica (2026-2)](docs/planificacion-academica.md) — Plan de evaluación, consideraciones del informe, temario de exposiciones, stack mínimo y cronograma de Semanas 1–14.
- [Informe de Avances: Semanas 1 a 5 (Markdown)](docs/informe-avances-semanas-1-5.md) — Informe consolidado bajo metodología **Kanban** hasta el Cierre del Hito 1 (TGS, Tablero Kanban/WIP/Backlog, Requisitos RF/RNF + Given-When-Then, Modelado UML I y II en Visual Paradigm CE, Prototipo UI/UX).
- [Informe de Avances: Semanas 1 a 5 (Word editable .docx)](docs/informe-avances-semanas-1-5.docx) — Versión editable en Microsoft Word con diagramas UML de Visual Paradigm CE y prototipos embebidos.
- [Documento de Diagramas UML 2.5 (Markdown)](docs/documento-diagramas.md) y [Word editable (.docx)](docs/documento-diagramas.docx) — Catálogo completo de las imágenes exportadas desde **Visual Paradigm Community Edition 18.1**.
- [Proyecto Visual Paradigm CE (.vpp)](docs/diagramas/MallOps_UML.vpp) e [Imágenes exportadas (PNG)](docs/diagramas/vp/) — Proyecto editable con los 7 diagramas UML 2.5 (`Casos de Uso`, `Actividades` y `Secuencia`/`Clases`).

### Diagnóstico y Análisis Preliminar (`docs-diagnostico-proyecto/`)
- [Proyecto a Resolver](docs-diagnostico-proyecto/Proyecto%20a%20resolver.md) — Enunciado oficial del Problema #42 y sus 4 subsistemas.
- [Desglose del Problema](docs-diagnostico-proyecto/Desglose%20del%20problema.md) — Glosario de dominio, decisiones de negocio (`D-01`..`D-10`), reglas (`RN-01`..`RN-16`), riesgos (`R-01`..`R-05`), matriz de trazabilidad y alcance MVP.
- [Solución Taller 1](docs-diagnostico-proyecto/solucion-taller-1.md) — Análisis sistémico TGS, ciclo de vida SDLC, ingeniería de requisitos y arquitectura preliminar.
- [Sustento Metodológico](docs-diagnostico-proyecto/Sustento%20Metodol%C3%B3gico%20del%20proyecto.md) — Marco teórico integrado (Pressman & Maxim, Sommerville, Kendall & Kendall e ISO/IEC/IEEE 42010:2022).
- [Diagnóstico mediante Taller 1](docs-diagnostico-proyecto/Diagn%C3%B3stico%20mediante%20Taller%201.md) — Guía base de preguntas del Taller 1.

---

## Stack Tecnológico Objetivo (Planificación UNEG + Herramientas Extras)

| Capa | Tecnología Base / Herramientas Extras |
| :--- | :--- |
| **Frontend (SPA)** | React 19, TypeScript, Tailwind CSS 4, Inertia.js v2, Radix UI, Lucide, Build: Vite 6 *(equivalente / complementario a Next.js + Tailwind)* |
| **Bridge** | Inertia.js + Ziggy |
| **Backend** | PHP 8.2 + Laravel 12 (`Eloquent ORM`, `Artisan`, `Tinker`) *(equivalente / complementario a Supabase / Node.js)* |
| **Base de Datos** | PostgreSQL (prod/dev) + SQLite (tests) |
| **Servidor Local** | Laravel Herd (`mallops.test`) |
| **Automatización** | n8n |
| **IA** | Integración de modelo IA para apoyo en auditoría y reporte de tokens |
| **Deploy** | Vercel / Cloud Deploy |
| **Repositorio** | GitHub |
