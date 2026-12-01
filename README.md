# Nova vs tc2: Definición de Tareas & Consistencia FDE (Foto del Éxito)

> **Dossier Técnico y Dashboard Interactivo**  
> Análisis del cambio de paradigma en la creación de tareas (de **Categoría y Rol fijo** en tc2 a **SKU puntual y Sala compartida** en Nova) y sus implicancias en la integridad analítica de **Foto del Éxito (Perfect Store)** en BigQuery y SQLMesh.

🌐 **Artefacto Web Online:** [https://aldocruzromero.github.io/nova-tasks-vs-tc2-fde/](https://aldocruzromero.github.io/nova-tasks-vs-tc2-fde/)

---

## 🎯 Resumen Ejecutivo

En la evolución de la plataforma Teamcore desde **tc2** hacia **Nova (Teamcore One / tc4)**, el motor de ejecución desacopló el concepto de tarea:
1. **En tc2:** Las tareas operativas estaban diseñadas alrededor de **bloques de surtido por categoría** y asignadas de manera unívoca a un **rol específico** (`Rol2Tarea`).
2. **En Nova:** Las tareas permiten granularidad a nivel de **un solo SKU puntual**, con asignación orientada a la **bolsa compartida de la sala**.

Si bien esta decisión otorga flexibilidad a la operación en sala, introduce **5 desajustes de consistencia críticos** en el cálculo de **Foto del Éxito (FDE)**:
* **Sesgo de Denominador:** FDE evalúa la categoría al 100%; medir 1 solo SKU genera una falsa compliancia del 100% en tiendas con quiebre masivo.
* **Descarte por Roles:** En FDE solo puntúan los roles de `fde_tramo_roles`. Al responder otro rol en la bolsa compartida de Nova, la medición se descarta silenciosamente (sala en 0%).
* **Pérdida de Jerarquía:** El 100% de los bundles de respuestas en QA registran `product_hierarchy: null`, forzando JOINs ciegos en SQLMesh.
* **Ausencia de Cálculo de Cumplimiento en Origen (Brecha E8):** La tarea solo guarda respuestas a preguntas dinámicas; SQLMesh debe reinventar la lógica de negocio.
* **Fragmentación Temporal (Regla R8):** Micro-alertas de algoritmo por SKU dispersas en la semana diluyen la foto instantánea de la visita.

---

## 📊 Matriz Comparativa Rápida

| Dimensión | tc2 (Legacy Django) | Nova (Teamcore One / tc4) | Impacto / Evidencia |
| :--- | :--- | :--- | :--- |
| **Granularidad** | Macro: Marca y Categoría completa (`create.py`) | Micro: 1 SKU puntual (`Association.products: [Product]`) | Flexibilidad operativa vs Sesgo de muestra en BI |
| **Asignación de Rol** | Acople estricto `Rol2Tarea` (`tareas_diarias.py`) | Bolsa compartida de local (`interpreter/index.ts:668`) | Mediciones descartadas por filtro de `fde_tramo_roles` |
| **Tareas de Algoritmo** | 1 tarea consolidada por Local + Categoría | 1 evento independiente por Local + SKU (`algorithm_service.go:605`) | Fragmentación temporal a lo largo de la semana |
| **Cálculo de Cumplimiento** | Evaluado en origen (`MA_Ejecuciones/utils.py`) | Delegado a SQLMesh en BigQuery (Brecha E8) | La tarea no tiene noción de cumplimiento propio |
| **Validación de Catálogo** | Estricta (bloquea creación si SKU no existe) | Permisiva (responde HTTP 201 ante SKUs inexistentes, Caso D3) | Respuestas huérfanas que jamás cruzan en BigQuery |
| **Carga Masiva (Excel)** | Columnas Marca y Categoría | Columna Producto (código de SKU por fila) | Plantillas precargadas por tenant |

---

## 🔍 Catálogo de los 24 Gotchas Identificados

El dashboard clasifica e indexa 24 gotchas técnicos medidos en código y QA:

1. **GOT-01 (Crítica · FDE):** Falsa compliancia por denominador ciego en SQLMesh (`COUNT(cumple) / COUNT(respuestas)`).
2. **GOT-02 (Crítica · Roles):** Descarte silencioso de respuestas en BigQuery por no coincidir con `fde_tramo_roles`.
3. **GOT-03 (Crítica · Catálogo):** `product_hierarchy: null` en el 100% de bundles de respuestas en QA (Observación O7).
4. **GOT-04 (Alta · Catálogo):** Aceptación permisiva de SKUs inexistentes en creación con HTTP 201 (Caso D3).
5. **GOT-05 (Alta · FDE):** CADUCADO sin mes/año de fin bloquea meses futuros perpetuamente (Gotcha 1 de FDE).
6. **GOT-06 (Alta · Tareas):** Tareas perpetuas en estado `ASSIGNED` tras ser respondidas (Caso C1 / GAP-LFC-01).
7. **GOT-07 (Crítica · Seguridad):** Fuga de respuestas entre tenants en `GET /answers/` sin parámetro company (Observación O1 / GAP-SEC-01).
8. **GOT-08 (Alta · Seguridad):** Listado de tareas de otra organización manipulando el header `x-teamcore-tenant` (Observación O2).
9. **GOT-09 (Alta · FDE):** Descarte de eventos en collector por falta de canonical mapping (Observación O4 / GAP-DAT-01).
10. **GOT-10 (Media · FDE):** Desfase horario UTC vs Chile en la medianoche del día 1 de activación (Gotcha 9 de FDE).
11. **GOT-11 (Media · Tareas):** Medición única ignorada con `is_unique_measurement = true` (Caso C2 / GAP-LFC-02).
12. **GOT-12 (Media · Seguridad):** Mismatch de tenant ID con guión bajo vs punto que bloquea `store_role` (Observación O3).
13. **GOT-13 (Media · Catálogo):** Configuraciones activas que apuntan a muebles inexistentes en catálogo (Observación O6).
14. **GOT-14 (Media · Tareas):** Exhibición pactada sin `agreement_details` aceptada en DRAFT (Caso D2 / GAP-VAR-03).
15. **GOT-15 (Alta · FDE):** Ausencia de validación de solapamiento de locales entre FDEs vigentes (Brecha B1).
16. **GOT-16 (Media · FDE):** Función de límite de peso mensual huérfana de llamada en runtime (Brecha B2).
17. **GOT-17 (Baja · Seguridad):** Edición de escala Semáforo sin validación del grupo `fde_editar_escala` (Brecha B3).
18. **GOT-18 (Baja · FDE):** Auditoría de cancelación de tramos atribuida a `servicio` anónimo (Brecha B4).
19. **GOT-19 (Media · Algoritmo):** Fragmentación temporal de alertas de algoritmo dispersas en la semana (Regla R8).
20. **GOT-20 (Media · Tareas):** Rechazo de plantillas masivas tipo CHECKLIST con HTTP 400 (Caso C7 / GAP-VAR-01).
21. **GOT-21 (Baja · Catálogo):** Falta de auto-creación de tipos de promoción nuevos en importación masiva (Caso P2).
22. **GOT-22 (Media · Roles):** Plantilla de Facing captura por Marca mientras FDE evalúa por SKU (GAP-VAR-06).
23. **GOT-23 (Media · FDE):** Desaparición de columna de cumplimiento en reportes descargados (Caso C4 / Brecha E8).
24. **GOT-24 (Alta · Algoritmo):** Cero CronJobs desplegados en GKE para la corrida automática de algoritmos (Caso A3 / GAP-ALG-03).

---

## 🎛️ Simulador Interactivo de FDE

El artefacto web incorpora un simulador dinámico desarrollado en **Chart.js** donde se puede parametrizar:
- Surtido total activo de la sala (5 a 50 SKUs).
- SKUs incluidos en la tarea puntual de Nova (1 a 50).
- SKUs conformes encontrados en góndola.
- Switches de pertenencia a `fde_tramo_roles` y existencia en catálogo.

El simulador demuestra gráficamente la **distorsión analítica** entre el cumplimiento real de la sala y el puntaje naive reportado a Looker.

---

## 🛠️ Tecnologías Empleadas

- **Frontend:** Vanilla HTML5, CSS Variables (Dark/Light mode), Chart.js 4.4.1, Mermaid.js 10.8.0.
- **Microservicios Analizados:** `tc4-execution-configuration-service`, `tc4-execution-importer-service`, `tc4-execution-task-service`, `tc4-fde`, `tc4-tasks-event-collector`, `tc4-data-pipeline` (SQLMesh).
- **Entorno de Despliegue:** GitHub Pages con entrega vía CDN.

---

**Autor:** Aldo Cruz Romero  
**Fecha:** Diciembre 2026  
**Organización:** Teamcore Engineering
