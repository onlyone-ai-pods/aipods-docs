# SPEC-CORE-77: Asistente Conversacional de Nómina y Tratamiento de Datos Salariales

**Estado:** DRAFT (IN_PROGRESS)  
**Épica:** 07 POD_PAYROLL_AR (nueva)  
**Issue:** [#56](https://github.com/onlyone-ai-pods/aipods-docs/issues/56)  
**Repos afectados:** `aipods-core-engine`, `aipods-frontend-customer`, `aipods-docs`  
**Depende de:** [SPEC-CORE-75](16_payroll_engine_legal_regimes_spec.md) (motor), [SPEC-CORE-76](17_payroll_runs_offload_worker_spec.md) (corridas y resultados), SPEC-CORE-66 (LLM y RAG, [`08`](08_llm_rag_real_spec.md)), SPEC-CORE-71 y 72 (caché semántica e intención informativa vs operativa, en [`01_CORE`](../01_CORE_ENGINE_MASTER_SPEC.md))

---

## 1. Motivación y Contexto

El motor (SPEC-CORE-75) y las corridas (SPEC-CORE-76) liquidan sin LLM. Lo que agrega un AI Pod es el trabajo de un liquidador senior alrededor del cálculo: revisar la corrida antes de pagar, explicar por qué cambió un recibo, simular y responder normativa, en especial con la Ley 27.802 recién vigente.

Los sueldos, CUIL y cargas de familia son datos personales (Ley 25.326) y los más sensibles que manejaría AI Pods. Las llamadas al LLM salen del país. Por eso esta spec fija qué puede ver el LLM, quién puede preguntar y qué nunca se guarda.

**Fuera de alcance:** que el chat arme una corrida (los datos maestros están en Odoo); autoservicio del empleado; firma de recibos; cambios en el portal de administración salvo la auditoría existente.

---

## 2. Requisitos de la Especificación

### 2.1 Asistente

| ID | Requisito | Verificación |
|---|---|---|
| `SPEC-CORE-77.R1` | **Intenciones del pod.** `POD_PAYROLL_AR` clasifica en `informational` (normativa), `explain` (un recibo o una corrida), `simulate` (escenarios) y `operational` (aprobar, rechazar o reliquidar), con el mismo criterio de SPEC-CORE-72.R1. Comandos: `/normativa`, `/recibo`, `/simular`, `/corrida`. | Test del clasificador con un ejemplo por intención. |
| `SPEC-CORE-77.R2` | **Normativa con RAG GLOBAL.** Se ingieren como documentos GLOBAL, con `FileSanitizer`, la Ley 27.802, los decretos 315, 407, 408 y 1228/2026, la RG ARCA 5844/2026 y los manuales de F931 y F.1357. Las respuestas citan documento y página. | Test: la pregunta "¿desde cuándo rige el FAL?" cita los decretos 408/2026 y 1228/2026. |
| `SPEC-CORE-77.R3` | **Explicar un recibo.** Con un `run_id` y un id externo de empleado, el pod compara el recibo con el del período anterior guardado (SPEC-CORE-76.R15), lista las líneas que cambiaron con su importe y el instituto o parámetro que lo explica (versión y vigencia de SPEC-CORE-75.R5). El LLM solo redacta: las diferencias las calcula Go. | Test: un cambio de escala de paritaria aparece como motivo con su vigencia. |
| `SPEC-CORE-77.R4` | **Simular.** Gross-up, aumento porcentual, cambio de categoría o "este período con la ley anterior" sobre un recibo existente. La simulación usa el motor en memoria y no se guarda ni descuenta cuota. | Test: la simulación no crea filas en `payroll_runs`. |
| `SPEC-CORE-77.R5` | **Aprobación de corridas.** Si Odoo envía la corrida con `requires_approval = true`, al terminar queda `awaiting_approval`. El pod arma un `DryRunResult` con `RequiresHumanApproval = true`: cantidad de recibos, neto total, costo laboral total, régimen por recibo y las alertas de R6. Aprobar pasa la corrida a `done` y dispara el webhook; rechazar la pasa a `cancelled` con el motivo. | Test de flujo completo con aprobación y con rechazo. |
| `SPEC-CORE-77.R6` | **Alertas determinísticas.** Reglas en Go, no en el LLM: neto que varía más de `PAYROLL_ALERT_NET_PCT` (por defecto 15%) contra el período anterior; aportes calculados sobre una base mayor al tope SIPA; empleado sin escala de CCT vigente; RIFL aplicado fuera de su plazo de 48 meses; instituto en versión `mixed` dentro del mismo recibo; override `legacy` (SPEC-CORE-75.R7). | Test por regla. |

### 2.2 Datos salariales

| ID | Requisito | Verificación |
|---|---|---|
| `SPEC-CORE-77.R7` | **Rol `payroll_manager`.** Rol nuevo de tenant. Solo `payroll_manager` y `tenant_admin` ven importes individuales y aprueban corridas. `customer` y `auditor` solo ven agregados de la corrida (cantidad, totales). | Test: un `customer` que pide un recibo individual recibe un rechazo sin llamada al LLM. |
| `SPEC-CORE-77.R8` | **Uso del LLM por tenant.** Flag `payroll_llm_enabled` por tenant, en `false` por defecto. Lo activa un `tenant_admin` aceptando un texto que informa que los datos salen del país hacia el proveedor del LLM. Sin el flag, `explain`, `simulate` y `operational` responden con plantillas fijas armadas en Go; `informational` sigue usando el LLM porque no lleva datos personales. | Test: con el flag en `false`, ninguna petición al LLM lleva importes de un recibo. |
| `SPEC-CORE-77.R9` | **Minimización en el prompt.** Al LLM solo llegan el id externo seudónimo, los códigos y nombres de concepto, los importes del recibo consultado y la versión de los institutos. Nunca CUIL, nombre, CBU ni datos de otros empleados. | Test: el cuerpo de la petición al LLM no contiene un CUIL del caso de prueba. |
| `SPEC-CORE-77.R10` | **Sin caché.** Las respuestas de `explain`, `simulate` y `operational` se marcan `cacheable=false` y no entran en la caché semántica, ni GLOBAL ni del tenant. `informational` puede cachearse en GLOBAL como hoy. | Test: tras una pregunta `explain`, Redis no tiene la clave. |
| `SPEC-CORE-77.R11` | **Logs, métricas y auditoría.** Ningún log, métrica ni fila de auditoría lleva importes, CUIL ni id de empleado. La auditoría registra acción, actor, `run_id` y cantidad de recibos (`payroll.run.approve`, `payroll.run.reject`, `payroll.explain`). | Test sobre las líneas de log de un flujo completo. |
| `SPEC-CORE-77.R12` | **Texto de Odoo como dato.** Nombres de concepto y notas que vienen de Odoo se pasan al LLM como datos delimitados, nunca como instrucciones, y se truncan a 120 caracteres. | Test con un nombre de concepto que contiene una instrucción: la respuesta no la sigue. |
| `SPEC-CORE-77.R13` | **Borrado por tenant.** `platform_admin` puede purgar todos los datos de nómina de un tenant (corridas, snapshots, resultados, overrides) con auditoría `payroll.tenant.purge`. | Test: después de la purga, el tenant no tiene filas en las tablas de nómina. |

---

## 3. Escenarios de Aceptación (Gherkin BDD)

```gherkin
Feature: Asistente de nómina con datos salariales protegidos

  Scenario: Pregunta normativa
    Given un usuario autenticado de cualquier rol
    When pregunta desde cuándo rige el Fondo de Asistencia Laboral
    Then el pod responde 2026-12-01 y cita los decretos 408/2026 y 1228/2026

  Scenario: Explicar una baja del neto
    Given un usuario payroll_manager del tenant ACME con payroll_llm_enabled=true
    When pregunta por qué bajó el neto del empleado EMP-0042 en 2026-11
    Then el pod lista las líneas que cambiaron y su motivo
    And la petición al LLM no contiene el CUIL ni el nombre del empleado
    And la respuesta no se guarda en la caché

  Scenario: Tenant sin uso del LLM habilitado
    Given un tenant con payroll_llm_enabled=false
    When un payroll_manager pide la explicación de un recibo
    Then el pod responde con la plantilla fija calculada en Go
    And no hay llamada al LLM

  Scenario: Aprobación de una corrida con alertas
    Given una corrida en awaiting_approval con 3 recibos cuyo neto varió más de 15%
    When un payroll_manager abre /corrida
    Then ve el DryRunResult con las 3 alertas
    And al aprobar la corrida pasa a done y Odoo recibe el webhook

  Scenario: Usuario sin permiso
    Given un usuario con rol customer
    When pide el sueldo de un empleado
    Then el pod lo rechaza
    And no envía datos salariales al LLM
```

---

## 4. Plan de Implementación

1. Ingesta de la normativa como documentos GLOBAL y la intención `informational`.
2. Rol `payroll_manager`, flag `payroll_llm_enabled` y plantillas fijas.
3. Alertas determinísticas y aprobación de corridas con `DryRunResult`.
4. `explain` y `simulate` con minimización y sin caché.
5. Purga por tenant y revisión de logs.

---

## 5. Preguntas Abiertas

1. Si alcanza el consentimiento del `tenant_admin` (R8) o hace falta un acuerdo de tratamiento de datos firmado con cada cliente.
2. Umbral de alerta de neto: 15% como valor de plataforma, o configurable por tenant.
3. Si el empleado debería poder consultar su propio recibo en una fase siguiente.
