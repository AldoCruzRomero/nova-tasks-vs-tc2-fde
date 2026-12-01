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

## 🎯 Catálogo de los 10 Gotchas de Usuario en FDE (Tríada Rol · Tarea · Local)

Foto del Éxito se fundamenta estrictamente en tres preguntas operativas: **¿Quién mide? (Rol)**, **¿Qué y cómo se mide? (Tarea y Categoría)** y **¿Dónde y cuándo se mide? (Local y Vigencia)**. El catálogo documenta los 10 desajustes críticos a nivel de usuario en tienda:

1. **GOT-01 (Crítica · Tarea ↔ Local/Categoría):** *El Espejismo del SKU Único.* El promotor audita 1 solo SKU que sí estaba en repisa; FDE califica la categoría al 100% (Verde) en Looker a pesar de que los otros 19 SKUs de la sala están en quiebre total.
2. **GOT-02 (Crítica · Rol ↔ Tarea ↔ Local):** *El Esfuerzo Invisible.* Un reponedor o personal de apoyo ejecuta la tarea en la sala (bolsa compartida), pero FDE solo premia al rol "Promotor". La medición se descarta silenciosamente y la tienda saca 0%.
3. **GOT-03 (Crítica · Tarea ↔ Categoría):** *La Auditoría Fantasma.* Tareas creadas con SKUs inexistentes o mal tipeados (aceptadas por Nova con HTTP 201) y enviadas sin jerarquía (`product_hierarchy: null`). No cruzan con el catálogo y la auditoría desaparece del informe de FDE.
4. **GOT-04 (Alta · Local ↔ FDE):** *Metas Contradictorias por Solapamiento de Locales.* Dos configuraciones de FDE activas en el mismo mes incluyen la misma sala comercial sin validación de cruces (Brecha B1), generando doble cómputo de notas.
5. **GOT-05 (Alta · Rol ↔ Tarea ↔ Local):** *Guerra de Versiones por Medición Única Ignorada.* Dos promotores en la misma tienda responden cosas contradictorias para la misma tarea el mismo día. Nova no bloquea el reenvío y FDE recibe dos fotos opuestas.
6. **GOT-06 (Alta · Tarea ↔ Local/Ruta):** *El Rompecabezas Semanal de Algoritmo.* Alertas diarias emitidas en días donde el promotor no tiene visita programada. La tienda acumula tareas vencidas y sale en rojo en FDE a pesar de que las visitas reales fueron perfectas.
7. **GOT-07 (Media · Local ↔ Tiempo):** *La Auditoría Nocturna que Cayó en el Mes Siguiente.* Auditorías realizadas a las 21:30 en Chile el último día del mes caen en la canasta del mes siguiente por desfase con el horario UTC del servidor de Nova.
8. **GOT-08 (Media · Tarea ↔ Local/Contrato):** *Exhibición Pactada sin Acuerdo Comercial.* Tareas creadas sin datos del contrato comercial ni obligación pactada con la cadena. En FDE es imposible verificar si el supermercado cumplió el espacio pagado.
9. **GOT-09 (Media · Tarea ↔ SKU ↔ Local):** *Facing por Marca que Oculta la Pérdida del Producto Estrella.* La tarea de facing solo cuenta caras de la Marca en general: la tienda aprueba en FDE aunque el SKU más rentable haya sido desplazado del lineal.
10. **GOT-10 (Media · Tarea ↔ Rol):** *Ceguera Operativa en Sala.* En Nova la tarea no calcula cumplimiento en la visita; el promotor y el supervisor quedan a ciegas en la sala hasta que el pipeline de BI procesa los datos días después en la central.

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
