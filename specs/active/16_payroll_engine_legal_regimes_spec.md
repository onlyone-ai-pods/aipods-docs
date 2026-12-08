# SPEC-CORE-75: POD_PAYROLL_AR — Motor de Liquidación con Régimen Legal Versionado (Ley 27.802 y Régimen Anterior)

**Estado:** DRAFT (IN_PROGRESS)  
**Épica:** 07 POD_PAYROLL_AR (nueva)  
**Issue:** [#54](https://github.com/onlyone-ai-pods/aipods-docs/issues/54)  
**Repos afectados:** `aipods-core-engine`, `aipods-docs`  
**Depende de:** SPEC-CORE-33 (Swarm, en [`01_CORE`](../01_CORE_ENGINE_MASTER_SPEC.md)), SPEC-CORE-67 (Postgres y tenants, [`09`](09_auth_tenant_persistence_spec.md)), SPEC-CORE-73 (migraciones expand-only, PR #45)  
**Relacionadas:** [SPEC-CORE-76](17_payroll_runs_offload_worker_spec.md) (corridas por lote y worker en VPS aledaña), [SPEC-CORE-77](18_payroll_assistant_sensitive_data_spec.md) (asistente y datos salariales)

---

## 1. Motivación y Contexto

La liquidación de sueldos argentina vive hoy en una suite de Odoo 18 (repo `martinllanos/oo_l10n_hr_payroll`, rama `saas-0.1a`, commit `5c5f7f7` del 2026-11-18). Lectura del 2026-12-07:

1. **Cálculo monolítico en Python.** 47 reglas salariales en XML (33 en el core, el resto en Ganancias, sindicatos, ART y contabilidad). Ganancias RG830 relee todos los recibos del año de cada empleado en cada cálculo.
2. **Motor Go de prueba.** El hito del proyecto es sacar el cálculo del cliente. `compute_sheet` ya llama a `saas_engine_go`, pero ese motor calcula valores de ejemplo (básico, 11%, 3%, 3% y una Ganancias ficticia al 35%), ignora el tope SIPA, usa `float64` y no ejecuta Starlark. Al conectarlo, las 47 reglas dejaron de ejecutarse.
3. **Ley nueva.** La Ley 27.802 de Modernización Laboral se publicó en el Boletín Oficial el 2026-03-06 y rige desde esa fecha. Sus decretos reglamentarios ponen en vigencia institutos en fechas distintas (recibo nuevo 2026-06-01, incentivo RIFL para altas desde 2026-05-01, FAL desde 2026-12-01). Una cautelar suspendió 82 artículos entre el 2026-03-30 y el 2026-04-23.

Decisión de Martin (2026-12-07): el motor se basa en la ley nueva, pero tiene que poder liquidar con el régimen anterior. Eso cubre períodos devengados antes de cada vigencia, reliquidaciones retroactivas y relaciones alcanzadas por disposiciones transitorias.

Esta spec define el motor de cálculo puro y sus tablas. La entrada por lotes desde Odoo y la ejecución en otra VPS están en SPEC-CORE-76. El chat y las reglas de datos sensibles, en SPEC-CORE-77.

**Fuera de alcance:** generación de LSD / F931 y archivos bancarios (quedan en Odoo en esta fase); firma y entrega del recibo; contabilidad; altas y bajas en ARCA; cualquier interpretación jurídica que no esté cargada en las tablas legales.

---

## 2. Requisitos de la Especificación

### 2.1 Paquetes y contrato

| ID | Requisito | Verificación |
|---|---|---|
| `SPEC-CORE-75.R1` | **Motor puro.** Paquete `internal/payroll/engine` con una función `Calculate(ctx, run Run, rules RuleSnapshot) (Result, error)` sin I/O: no lee base de datos, red, reloj ni variables de entorno. Toda fecha sale de la corrida. El pod `POD_PAYROLL_AR` vive en `internal/pod/payroll` y solo carga tablas y llama al motor. | Test: el paquete `engine` no importa `database/sql`, `net/http`, `os` ni `time.Now` (chequeo con `go list -deps` en CI). |
| `SPEC-CORE-75.R2` | **Contrato de entrada versionado.** JSON Schema `payroll_run.v1` en `aipods-core-engine/contracts/`. Una corrida trae: período devengado (`YYYY-MM`), tipo (`monthly`, `biweekly`, `sac`, `final`, `adjustment`), datos del empleador (tamaño `mipyme` o `large`, actividad, alícuota ART) y una lista de empleados. Por empleado: id externo seudónimo, fecha de ingreso, antigüedad reconocida (art. 18 LCT), fecha de alta en ARCA, código de modalidad de contratación, CCT y categoría, jornada, básico si no sale de la escala, novedades del período y acumulados del año fiscal (remunerativo, retenciones de Ganancias, deducciones F.572). Nombre, CBU y domicilio no forman parte del contrato. El CUIL es opcional. | Test de esquema: un ejemplo válido pasa; uno con nombre o CBU falla. |
| `SPEC-CORE-75.R3` | **Contrato de salida.** Por recibo: líneas (código, concepto, clase `remunerative`, `non_remunerative`, `deduction` o `employer_contribution`, base, cantidad, tasa, importe), totales (bruto remunerativo, no remunerativo, deducciones, neto), contribuciones patronales por rubro y costo laboral total (para el recibo del art. 140 LCT y el Decreto 407/2026), versión de cada instituto aplicado, hash de tablas (R10) y advertencias. | Test de esquema sobre la salida de los casos dorados. |
| `SPEC-CORE-75.R4` | **Determinismo.** La misma corrida con el mismo hash de tablas produce la misma salida byte a byte, sin importar el orden de los empleados en la entrada ni la cantidad de goroutines. | Test: 50 ejecuciones con orden aleatorio y `GOMAXPROCS` 1 y 8 dan salidas idénticas. |

### 2.2 Régimen legal versionado

El régimen no es un interruptor único. Cada instituto legal tiene su propia vigencia, y el motor elige la versión de cada uno por la fecha que lo rige.

| ID | Requisito | Verificación |
|---|---|---|
| `SPEC-CORE-75.R5` | **Vigencia por instituto.** Tabla GLOBAL `payroll_legal_institutes`: código del instituto, versión (`legacy` o `ley_27802`), intervalos de vigencia, fecha que lo rige (`accrual` = devengamiento, `hire` = alta, `termination` = egreso, `payment` = pago), norma y artículo de origen con enlace. El motor resuelve cada instituto con la fecha indicada. Ejemplo: en la corrida de 2026-12, el FAL se resuelve por devengamiento y el RIFL por la fecha de alta de cada empleado. | Test: una corrida de 2026-02 usa todas las versiones `legacy`; una de 2026-12 usa `ley_27802` en los institutos vigentes y `legacy` en los demás. |
| `SPEC-CORE-75.R6` | **Suspensiones.** Un instituto admite intervalos suspendidos, cada uno con su fuente y su alcance: toda la plataforma (por ejemplo, la cautelar del 2026-03-30 al 2026-04-23) o solo uno o más CCT (por ejemplo, el tope del art. 133 en Comercio por la Disposición 839/2026). En un intervalo suspendido rige la versión `legacy` para lo alcanzado. Cargar o levantar una suspensión es una nueva versión de la tabla, sin deploy. | Test: con una suspensión cargada, un período dentro del intervalo usa `legacy`; al levantarla, una reliquidación del mismo período usa la versión que diga la tabla nueva. |
| `SPEC-CORE-75.R7` | **Régimen anterior forzado.** Para relaciones alcanzadas por disposiciones transitorias, convenios con ultraactividad u órdenes judiciales, la corrida puede pedir `legacy` por empleado e instituto. Solo se admite en institutos marcados como `overridable` en la tabla, exige un motivo de texto y queda en la auditoría con el actor. | Test: override en un instituto `overridable` aplica `legacy` y escribe `payroll.regime_override` en `audit_log`; en uno no `overridable` la corrida responde 422. |
| `SPEC-CORE-75.R8` | **Reliquidación retroactiva.** Una corrida `adjustment` declara el período original. El motor usa las versiones de institutos y parámetros vigentes en ese período, salvo los parámetros que el ajuste cambia de forma explícita (por ejemplo, una escala de paritaria retroactiva). | Test: un ajuste de 2026-01 liquidado en 2026-12 no aplica FAL ni el formato de costo laboral de 2026-06. |
| `SPEC-CORE-75.R9` | **Régimen informado.** Cada recibo informa `regime_summary`: `legacy` si todos los institutos aplicados son `legacy`, `ley_27802` si todos son nuevos, o `mixed` con la lista de institutos y su versión. | Test sobre los tres casos. |

### 2.3 Institutos a modelar en la primera versión

Los valores de esta tabla se cargan como parámetros GLOBAL (R11), nunca en el código, y no se activan en producción hasta cotejarlos con el texto del Boletín Oficial (R13). FAL y art. 133 se cotejaron el 2026-12-07 con el Decreto 408/2026 en la biblioteca de ARCA y con notas que transcriben la ley.

| Instituto | Régimen anterior (`legacy`) | Ley 27.802 (`ley_27802`) | Vigencia y fecha que lo rige | Fuente |
|---|---|---|---|---|
| Contribuciones patronales RIFL | Régimen general | 5% total (2% SIPA, Asignaciones Familiares y Fondo Nacional de Empleo + 3% INSSJP) durante 48 meses desde el alta; modalidad 710; excluye empleadores en REPSAL | Altas del 2026-05-01 al 2027-04-30; rige por `hire` | Decreto 315/2026, RG ARCA 5844/2026 |
| Fondo de Asistencia Laboral (FAL) | No existe | Contribución patronal del 1% (grandes) o 2,5% (MiPyME con certificado) sobre la base de contribuciones al SIPA. No suma costo: el empleador la detrae de sus contribuciones a los subsistemas de las Leyes 19.032, 24.013, 24.241 y 24.714. No aplica a relaciones en RIFL ni a sector público, casas particulares y construcción | Desde 2026-12-01 (Decreto 1228/2026 prorrogó el 2026-11-01 original); rige por `accrual` | Ley 27.802, Decreto 408/2026 art. 24, Decreto 1228/2026 |
| Recibo y costo laboral (art. 140 LCT) | Recibo sin costo laboral | Cuatro secciones, contribuciones patronales por trabajador y resumen de costo laboral por rubro; antigüedad reconocida si difiere del ingreso | Desde 2026-06-01; rige por `accrual` | Decreto 407/2026 |
| Beneficios sociales (art. 103 bis) | Lista anterior | Lista ampliada (comedor externo, planes médicos, capacitación), no remunerativos | 2026-03-06; `accrual` | Ley 27.802 |
| Propinas (art. 104) | Remunerativas si son habituales | No remunerativas aunque sean habituales | 2026-03-06; `accrual` | Ley 27.802 |
| Componentes dinámicos (art. 104 bis) | No existe | Conceptos que no generan derecho adquirido; atributo del concepto | 2026-03-06; `accrual` | Ley 27.802 |
| Moneda de pago (art. 105) | Pesos; salario en especie admitido | Admite moneda extranjera; elimina el salario en especie | 2026-03-06; `payment` | Ley 27.802 |
| Tope de aportes sindicales por convenio (art. 133, modifica art. 9 Ley 14.250) | Lo que fije cada CCT (por ejemplo, aporte solidario de Comercio del 2,5%) | Aportes y contribuciones de convenio a favor del sindicato, de afiliados o no afiliados (aporte o cuota solidaria), hasta 2% de la remuneración. Excluye la cuota de afiliación. Base: básico de convenio y remuneraciones normales, habituales y mensuales; sin premios, horas extra, SAC ni sumas no remunerativas. Es una deducción del recibo, no una contribución. Suspendido en Comercio (CCT 130/75) por la Disposición DNRyRT 839/2026 mientras dure la cautelar | 2026-03-06; `accrual`; suspensión por CCT (R6) | Ley 27.802 art. 133, Decreto 407/2026, Disposición 839/2026 |
| Tope de contribuciones patronales a cámaras empresarias (art. 133) | Lo que fije cada CCT | Hasta 0,5% de la remuneración; solo para empleadores afiliados a las cámaras firmantes | 2026-03-06; `accrual`; suspensión por CCT (R6) | Ley 27.802 art. 133, Decreto 407/2026 |
| Antigüedad en reingreso (art. 18) | Se computa el período anterior | Solo si entre egreso y reingreso pasan menos de 2 años | 2026-03-06; `hire` | Ley 27.802 |
| Base indemnizatoria (art. 245) | Mejor remuneración mensual, normal y habitual | Remuneración mensual devengada; excluye SAC, vacaciones y premios no mensuales; habitual si se devengó al menos 6 meses del último año; tope 3 veces el promedio del convenio con piso del 67% | 2026-03-06; `termination` | Ley 27.802 |
| Preaviso | Régimen anterior | 1 mes hasta 5 años de antigüedad, 2 meses si supera 5; sin preaviso en período de prueba | 2026-03-06; `termination` | Ley 27.802 |
| Vacaciones | Período legal y aviso anterior | Fraccionables en bloques de al menos 7 días; aviso de 30 días | 2026-03-06; `accrual` | Ley 27.802 |
| Banco de horas | Horas extra pagas | Horas extra compensables con banco de horas o francos, por acuerdo | 2026-03-06; `accrual` | Ley 27.802 |

### 2.4 Tablas y datos

| ID | Requisito | Verificación |
|---|---|---|
| `SPEC-CORE-75.R10` | **Snapshot y hash de tablas.** Antes de calcular, el pod arma un `RuleSnapshot` con todas las filas de institutos, parámetros y fórmulas que aplican a la corrida, y calcula su SHA-256. El hash queda en cada resultado y permite reproducir el cálculo. | Test: cambiar un parámetro cambia el hash; volver al valor anterior lo restituye. |
| `SPEC-CORE-75.R11` | **Persistencia.** Migración expand-only con el siguiente número libre en `main` (cumple SPEC-CORE-73.R14): `payroll_legal_institutes`, `payroll_parameters` (código, valor `NUMERIC`, `valid_from`, `valid_to`, `tenant_id`, fuente) y `payroll_formulas` (fórmulas Starlark por CCT y versión). Toda consulta filtra `WHERE (tenant_id = $1 OR tenant_id = 'GLOBAL') AND status = 'ACTIVE'`, y la fila del tenant gana a la GLOBAL. | Test de store con dos tenants: ninguno ve los overrides del otro. |
| `SPEC-CORE-75.R12` | **Versiones sin borrado.** Las filas no se editan ni se borran: un cambio es una fila nueva con su vigencia. `platform_admin` publica filas GLOBAL y `tenant_admin` las de su tenant, por API de administración, con auditoría `payroll.table.publish`. | Test: un `tenant_admin` que intenta publicar una fila GLOBAL recibe 403. |
| `SPEC-CORE-75.R13` | **Fuente obligatoria y verificación.** Toda fila GLOBAL lleva norma, artículo, enlace al Boletín Oficial o a ARCA y un campo `verified_by`. Una fila sin `verified_by` solo se usa en tenants con `payroll_sandbox = true`. | Test: una corrida de un tenant productivo con un instituto sin verificar responde 422 nombrando el instituto. |

### 2.5 Cálculo

| ID | Requisito | Verificación |
|---|---|---|
| `SPEC-CORE-75.R14` | **Aritmética decimal.** Montos y tasas en decimal exacto; nunca `float64`. Redondeo al centavo, mitad hacia arriba, por línea (el mismo criterio de Odoo para pesos). | Test: los casos de borde de redondeo dan el mismo centavo que Odoo. |
| `SPEC-CORE-75.R15` | **Conceptos de la primera versión.** Básico por escala de CCT y período, antigüedad, presentismo, horas extra al 50% y 100% y banco de horas, adicionales de convenio, SAC, vacaciones, aportes (jubilación, INSSJP y obra social con tope SIPA), contribuciones patronales por rubro (con RIFL y FAL según R5), ART, cuotas sindicales con el tope del art. 133 y sus suspensiones por CCT, Ganancias 4ta categoría, gross-up, y liquidación final (art. 245, preaviso, integración del mes, vacaciones no gozadas, SAC proporcional). | Un caso dorado por concepto en R18. |
| `SPEC-CORE-75.R16` | **Ganancias sin histórico.** Ganancias usa los acumulados que trae la corrida y las tablas del Art. 94 y del Art. 30 vigentes en el período. El motor no lee recibos anteriores. | Test: el mismo empleado con acumulados distintos da retenciones distintas sin acceso a base de datos. |
| `SPEC-CORE-75.R17` | **Fórmulas de convenio en Starlark.** Cada CCT puede definir fórmulas en Starlark, sin acceso a archivos, red ni reloj. Programas precompilados en caché por hash; límite de pasos por ejecución (`SetMaxExecutionSteps`). Una fórmula que excede el límite o falla marca solo ese recibo con error. | Test: una fórmula con un bucle infinito corta por el límite y el resto de la corrida termina. |
| `SPEC-CORE-75.R18` | **Paralelismo acotado.** Los recibos se calculan con un pool de goroutines del tamaño de `GOMAXPROCS` (patrón Swarm). Un error en un recibo no corta la corrida: la corrida termina `partial` con los recibos fallidos y su motivo. | Test con un recibo inválido entre 1.000: 999 correctos y estado `partial`. |

### 2.6 Paridad y rendimiento

| ID | Requisito | Verificación |
|---|---|---|
| `SPEC-CORE-75.R19` | **Paridad con Odoo.** Casos dorados exportados de la suite Odoo con las reglas locales activas (los 11 empleados de demo y una muestra del padrón de estrés del repo payroll), sin datos personales reales. El motor iguala cada línea al centavo para los períodos en régimen `legacy`. Para `ley_27802`, los casos dorados los valida un contador antes de usarse. Un tenant no pasa a usar el motor sin un reporte de paridad del 100% en sus CCT. | Test de CI `TestGoldenParity`; reporte de paridad por CCT. |
| `SPEC-CORE-75.R20` | **Medición antes de meta.** La spec no fija tiempos hasta medir la línea base de Odoo y del motor con 1.000 y 10.000 recibos. Meta inicial a confirmar con esa medición: 10.000 recibos en menos de 60 s en un worker de 4 vCPU. | Benchmark `BenchmarkRun10k` en CI con el resultado en el PR. |
| `SPEC-CORE-75.R21` | **Métricas.** `aipods_payroll_receipts_total{status}`, `aipods_payroll_calc_seconds` (histograma por corrida) y `aipods_payroll_formula_errors_total`. Sin etiqueta de tenant ni de empleado, y sin montos. | Test del collector. |

### 2.7 Aprovisionamiento de datos

Hoy, en la suite Odoo, las reglas salariales, estructuras, categorías de CCT, parámetros y tablas de Ganancias se cargan como archivos XML al instalar cada módulo; las paritarias se cargan a mano con un asistente; y el motor Go de prueba siembra dos reglas fijas en MongoDB desde el código. La actualización remota (paquetes OTA) está diseñada pero el lado cliente no está implementado, y las tablas de Ganancias llegan hasta el segundo semestre de 2025. Esta sección define de dónde salen los datos del motor y cómo se mantienen.

| ID | Requisito | Verificación |
|---|---|---|
| `SPEC-CORE-75.R22` | **Tipos de dato y responsable.** Cinco tipos, cada uno con su dueño: (1) institutos y parámetros legales (topes, alícuotas, SMVM, tablas Art. 94 y Art. 30): GLOBAL, los publica `platform_admin`; (2) catálogo de conceptos (código, clase, código ARCA para LSD, si es remunerativo y su base): GLOBAL, `platform_admin`; (3) escalas de CCT homologadas por categoría y vigencia: GLOBAL, `platform_admin`; (4) fórmulas Starlark por CCT: GLOBAL, `platform_admin`; (5) acuerdos de empresa, conceptos propios y overrides: por tenant, `tenant_admin`. | Test de permisos por tipo y rol. |
| `SPEC-CORE-75.R23` | **Formato de carga.** Cada tipo se publica en lote con un archivo JSON validado por su JSON Schema en `contracts/` (`payroll_parameters.v1`, `payroll_concepts.v1`, `payroll_cct_scales.v1`, `payroll_formulas.v1`), por `POST /api/v1/admin/payroll/tables/:type`. Se acepta también CSV para escalas de CCT, que es como llegan las paritarias. | Test: un archivo válido entra; uno con una vigencia superpuesta para el mismo código responde 422 con las filas en conflicto. |
| `SPEC-CORE-75.R24` | **Publicación en dos pasos.** Una carga primero queda `staged`: el core devuelve las diferencias contra lo vigente y corre los casos dorados afectados (R19) con las filas nuevas. Recién con `POST …/publish` pasa a `ACTIVE`. Una fórmula Starlark no se publica si falla un caso dorado de su CCT. | Test: una escala con error de tipeo que rompe un caso dorado queda en `staged` y no se usa en ninguna corrida. |
| `SPEC-CORE-75.R25` | **Carga inicial desde Odoo.** Un comando `aipods-cli payroll import-odoo` lee los XML de datos de la suite Odoo (reglas, estructuras, categorías, parámetros, tablas de Ganancias) y genera los archivos de R23, con las fórmulas Python de cada regla traducidas a Starlark o marcadas para traducir a mano. La salida se revisa y se publica con R24; el comando nunca publica solo. | Test con los XML de la suite: genera archivos válidos y lista las reglas que no pudo traducir. |
| `SPEC-CORE-75.R26` | **Calendario y huecos.** Cada tipo GLOBAL declara su cadencia (Ganancias por semestre, topes SIPA y SMVM por resolución, escalas por paritaria). Si una corrida cae en un período sin fila vigente para un dato que necesita, responde 422 nombrando el dato y el período, nunca usa el último valor conocido en silencio. Una alerta diaria avisa con 15 días de anticipación los datos sin fila para el período siguiente. | Test: una corrida de 2026-12 sin tabla Art. 94 del segundo semestre de 2026 responde 422. |
| `SPEC-CORE-75.R27` | **Catálogo hacia Odoo.** `GET /api/v1/pods/payroll/catalog` devuelve el catálogo de conceptos vigente (GLOBAL más los del tenant) para que Odoo cree o actualice sus `hr.salary.rule` con el mismo código, categoría y código ARCA, y pueda armar asientos y LSD con los resultados. Odoo no define conceptos que el motor no conozca. | Test: un concepto nuevo del tenant aparece en el catálogo de ese tenant y no en el de otro. |

---

## 3. Escenarios de Aceptación (Gherkin BDD)

```gherkin
Feature: Motor de liquidación con régimen legal versionado

  Scenario: Período anterior a la ley
    Given una corrida mensual del período 2026-02
    When el motor la calcula
    Then todos los institutos se resuelven en versión legacy
    And cada recibo informa regime_summary=legacy

  Scenario: Período con la ley vigente y el FAL en marcha
    Given una corrida mensual del período 2026-12 de un empleador grande
    When el motor la calcula
    Then aplica el FAL con la alícuota vigente para empleadores grandes
    And el recibo incluye el costo laboral por rubro

  Scenario: Alta alcanzada por el RIFL
    Given un empleado con fecha de alta 2026-06-15 y modalidad 710
    When el motor calcula el período 2026-12
    Then las contribuciones patronales usan las alícuotas RIFL
    And un empleado dado de alta en 2026-04 de la misma corrida usa el régimen general

  Scenario: Reliquidación retroactiva
    Given una corrida adjustment del período 2026-01 creada en 2026-12
    When el motor la calcula
    Then usa las versiones legacy vigentes en 2026-01
    And no aplica el FAL

  Scenario: Régimen anterior por disposición transitoria
    Given un empleado con override legacy en el instituto base_indemnizatoria y un motivo
    When el motor calcula su liquidación final
    Then la base del art. 245 se calcula con la versión legacy
    And la auditoría registra payroll.regime_override con el actor y el motivo

  Scenario: Instituto sin verificar en un tenant productivo
    Given el instituto tope_retencion_sindical sin verified_by
    When un tenant productivo envía una corrida
    Then el sistema responde HTTP 422 nombrando el instituto

  Scenario: Paritaria cargada con un error
    Given una escala de Comercio en staged con un básico mal tipeado
    When el core corre los casos dorados de Comercio
    Then informa los casos que cambian y la escala no pasa a ACTIVE

  Scenario: Período sin tabla de Ganancias
    Given ninguna tabla Art. 94 vigente para 2026-12
    When un tenant envía una corrida de 2026-12
    Then el sistema responde HTTP 422 nombrando la tabla y el período
```

---

## 4. Plan de Implementación

1. Contrato `payroll_run.v1` y salida, con casos dorados exportados de Odoo.
2. Migración de tablas, store con filtro de tenant, carga en dos pasos (R23, R24) y carga inicial desde los XML de Odoo (R25).
3. Motor `legacy`: escalas CCT, aportes con tope, contribuciones, SAC, Ganancias. Paridad al 100%.
4. Institutos de la Ley 27.802, uno por PR, cada uno con su fila verificada.
5. Starlark, pool de goroutines, métricas y benchmark.
6. Catálogo hacia Odoo (R27) y alertas de huecos (R26).

Cada PR de código va en rama `feat/` con referencia a `SPEC-CORE-75`, después de mergear esta spec. Gates: `go vet`, `gosec`, `go test`.

---

## 5. Fuentes

Consultadas el 2026-12-07. Son fuentes secundarias; R13 exige cotejar cada valor con el Boletín Oficial antes de verificarlo.

- [Promulgación Ley 27.802 de Modernización Laboral (EY Argentina)](https://www.ey.com/es_ar/technical/tax/tax-alerts-argentina/promulgacion-ley-27802-modernizacion-laboral)
- [Reforma laboral 2026: 4 cambios en la liquidación de sueldos (Estudio Maroni)](https://www.estudiocontablemaroni.com.ar/blog/posts/reforma-laboral-2026-los-4-cambios-que-ya-impactan-en-la-liquidacion-de-sueldos-c214828facdb/)
- [Reforma laboral: qué cambia en los recibos de sueldo (Aconpy)](https://blog.aconpy.com/2026/03/27/reforma-laboral-que-cambia-en-los-recibos-de-sueldo-y-como-impacta-en-la-liquidacion/)
- [Libro de Sueldos Digital en 2026 (Rankmi)](https://www.rankmi.com/blog/libro-de-sueldos-digital-en-2026-cambios-reforma-laboral)
- [Decreto 408/2026, FAL (biblioteca de ARCA)](https://biblioteca.arca.gob.ar/dcp/DEC_C_000408_2026_05_29)
- [El FAL ya rige: 1% o 2,5% (Eduardo German, 2026-12-02)](https://eduardogerman.com/2026/12/02/fondo-asistencia-laboral-fal-rige-indemnizaciones-1-2-5-por-ciento-2028/)
- [Límites a las cuotas solidarias (Infobae)](https://www.infobae.com/politica/2026/03/11/la-reforma-laboral-les-puso-limites-a-las-cuotas-solidarias-pero-los-sindicatos-no-tienen-apuro-en-cumplir-con-la-ley/)
- [Aportes sindicales: cambios de la Ley 27.802 (Estudio Piccinini)](https://www.estudiopiccinini.com.ar/leyes-reformas/aportes-y-contribuciones-sindicales-que-cambio-con-la-ley-27-802-y-su-reglamentacion/)
- [Comercio: suspensión de los topes, Disposición 839/2026 (Arizmendi)](https://arizmendi.ar/comercio-suspenden-temporalmente-los-topes-de-la-ley-27-802-para-aportes-sindicales)
- [Decreto 407/2026, reglamentación de la Ley 27.802 (PDF)](https://sindicatos.com.ar/wp-content/uploads/2026/06/REGLAMENTACION-REFORMA-LABORAL.pdf)

---

## 6. Preguntas Abiertas

1. Tope del art. 133: si el 2% es un tope conjunto para todos los aportes de convenio del trabajador o uno por concepto (la ley habla en plural; falta el texto oficial completo).
2. Si la suspensión de Comercio se extiende a otros CCT con cautelares propias.
3. Cautelar: si al levantarse corresponde reliquidar los períodos suspendidos o solo aplicar desde la fecha de la Cámara.
4. Quién firma `verified_by` en las tablas GLOBAL: Martin, un contador externo o ambos.
