# SPEC-CORE-76: Corridas de Nómina por Lote desde Odoo y Worker de Cómputo en VPS Aledaña

**Estado:** DRAFT (IN_PROGRESS)  
**Épica:** 07 POD_PAYROLL_AR (nueva)  
**Issue:** [#55](https://github.com/onlyone-ai-pods/aipods-docs/issues/55)  
**Repos afectados:** `aipods-core-engine`, `aipods-frontend-customer`, `aipods-docs`, variables y compose de `deploy/` (no versionados); del lado Odoo, repo `martinllanos/oo_l10n_hr_payroll` (spec propia en su `openspec/`)  
**Depende de:** [SPEC-CORE-75](16_payroll_engine_legal_regimes_spec.md) (motor y contrato), SPEC-CORE-67 (JWT RS256 y tenants, [`09`](09_auth_tenant_persistence_spec.md)), SPEC-CORE-73 (apagado elegante, migraciones expand-only, PR #45), SPEC-CORE-27 y 65 (Native Vault)  
**Se apoya en:** hoja de ruta de escalado, PR #47 / issue #46: Etapa 1 punto 1 (host dedicado, decisión D1) y Etapa 2 punto 4 (trabajo asíncrono con workers del mismo binario)

---

## 1. Motivación y Contexto

1. **Hoy se calcula un recibo por llamada.** El Odoo cliente llama al Odoo proveedor (`saas_core_provider`), que valida la suscripción y reenvía al motor Go. Son dos saltos HTTP y una escritura ORM por recibo, con dos procesos Python en el camino.
2. **El servidor principal es chico y compartido.** `oracle-vps` tiene 4 CPU ARM y 23 GiB, y corre el core, Postgres, Redis, los portales y Odoo. El chat espera al LLM y casi no usa CPU; una corrida de nómina es lo contrario: CPU durante segundos o minutos.
3. **Requisito de Martin (2026-12-07):** el pod tiene que poder procesar en una VPS aledaña para no sobrecargar el servidor principal.

La hoja de ruta de escalado (PR #47) ya plantea workers del mismo binario para sacar trabajo largo del ciclo HTTP, y descarta microservicios por pod porque los pods no tienen cargas distintas. La nómina es la excepción a esa regla: su carga es de CPU. Esta spec la resuelve con el mismo binario en un rol distinto, como propone la hoja de ruta, y no con un servicio aparte.

**Fuera de alcance:** el motor de cálculo (SPEC-CORE-75); el chat y las aprobaciones (SPEC-CORE-77); orquestador multi-nodo y autoescalado (Etapa 2 y 3 del roadmap); cambios en el módulo Odoo, salvo el contrato que tiene que cumplir.

---

## 2. Requisitos de la Especificación

### 2.1 API de corridas

| ID | Requisito | Verificación |
|---|---|---|
| `SPEC-CORE-76.R1` | **Crear corrida.** `POST /api/v1/pods/payroll/runs` con un cuerpo `payroll_run.v1` (SPEC-CORE-75.R2) y cabecera `Idempotency-Key` obligatoria. Responde `202` con `run_id` y estado `queued`. Errores de esquema: `422` con la lista de campos. Límite: `PAYROLL_MAX_RECEIPTS` (por defecto 20.000) y `PAYROLL_MAX_BODY_MB` (por defecto 32); por encima, `413`. | Test de handler: válido 202; inválido 422; excedido 413. |
| `SPEC-CORE-76.R2` | **Idempotencia.** La misma clave con el mismo hash de cuerpo devuelve la misma corrida. La misma clave con otro cuerpo devuelve `409`. Las claves se guardan 7 días. | Test con dos envíos iguales y uno distinto. |
| `SPEC-CORE-76.R3` | **Estado.** `GET /api/v1/pods/payroll/runs/:id` devuelve estado (`queued`, `running`, `awaiting_approval`, `done`, `partial`, `failed`, `cancelled`), contadores (total, calculados, con error), hash de tablas y fechas. `DELETE` cancela una corrida en `queued`. | Test de transiciones válidas e inválidas. |
| `SPEC-CORE-76.R4` | **Resultados.** `GET /api/v1/pods/payroll/runs/:id/results?page=N` devuelve hasta 500 recibos por página (SPEC-CORE-75.R3). Solo responde para corridas `done`, `partial` o aprobadas. | Test de paginación con 1.200 recibos. |
| `SPEC-CORE-76.R5` | **Webhook opcional.** El tenant configura una URL y el core avisa al terminar o cambiar de estado. Firma `X-AIPods-Signature` = HMAC-SHA256 del cuerpo con un secreto del tenant guardado en el vault. Reintentos con espera exponencial durante 24 h. El cuerpo lleva `run_id` y estado, nunca recibos. | Test: firma verificable; reintento tras un 500 del receptor. |
| `SPEC-CORE-76.R6` | **Aislamiento.** Toda lectura de corridas filtra por el `tenant_id` del token. Un tenant que pide la corrida de otro recibe `404`. | Test con dos tenants. |

### 2.2 Cuenta de servicio, licencia y cuota

| ID | Requisito | Verificación |
|---|---|---|
| `SPEC-CORE-76.R7` | **Rol `payroll_service`.** Rol de máquina que solo accede a `/api/v1/pods/payroll/runs*`. Un `tenant_admin` crea la cuenta desde el portal del cliente y obtiene un JWT RS256 con su `tenant_id`, válido 90 días. Se revoca con el `token_version` existente (migración `0002`). | Test: el token no accede a `/api/v1/chat/completions`; tras revocar, `401`. |
| `SPEC-CORE-76.R8` | **Atadura a la base Odoo.** Al crear la cuenta se puede atar a un `database.uuid` de Odoo. Cada petición manda `X-Odoo-DB-UUID`; si no coincide, `403`, alerta y auditoría `payroll.clone_suspected`. Reemplaza el anti-clonado de `saas_core_provider`. | Test con UUID distinto. |
| `SPEC-CORE-76.R9` | **Cuota por tenant.** El plan define recibos por mes. El contador se actualiza con un `UPDATE … RETURNING` atómico en Postgres al aceptar la corrida. Si la corrida supera lo que queda, `403` con `quota_exceeded` y el saldo. Se descuenta al aceptar y se devuelve lo no calculado si la corrida falla o se cancela. | Test con dos corridas en paralelo que juntas superan la cuota: una entra, otra no. |

### 2.3 Worker en VPS aledaña

| ID | Requisito | Verificación |
|---|---|---|
| `SPEC-CORE-76.R10` | **Roles del binario.** Variable `AIPODS_ROLE`: `api` (acepta corridas y no calcula), `payroll-worker` (calcula, sin rutas públicas, solo `/healthz` y `/metrics` en la interfaz privada) y `all` (desarrollo; hace ambas cosas). Sin la variable el valor es `all`, así el entorno de desarrollo no cambia. Producción declara `api` en el servidor principal. | Test de arranque por rol: rutas montadas en cada caso. |
| `SPEC-CORE-76.R11` | **Cola en Postgres.** La corrida aceptada queda en `payroll_runs` con estado `queued`. El worker la toma con `SELECT … FOR UPDATE SKIP LOCKED` a través de la API interna (R12) y la marca `running` con un lease de 5 minutos que renueva cada minuto. Si el lease vence, otro worker la retoma. Se elige Postgres y no NATS JetStream porque no suma un servicio expuesto entre hosts; ver la pregunta abierta 1. | Test: dos workers sobre la misma cola nunca toman la misma corrida; un worker muerto libera la corrida al vencer el lease. |
| `SPEC-CORE-76.R12` | **API interna.** El worker no tiene credenciales de Postgres. Usa `POST /internal/payroll/claim`, `GET /internal/payroll/runs/:id/snapshot`, `GET /internal/payroll/rules/:hash` y `POST /internal/payroll/runs/:id/results`. Esas rutas escuchan en un puerto aparte (`INTERNAL_LISTEN_ADDR`), atado a la IP privada, con mTLS; Traefik no las enruta. | Test: las rutas `/internal` no responden en el puerto público; sin certificado de cliente, falla el TLS. |
| `SPEC-CORE-76.R13` | **Red privada.** El servidor principal y la VPS aledaña se conectan por red privada (subred privada del proveedor o WireGuard). La VPS aledaña no expone puertos a Internet. Los certificados mTLS se guardan en el vault y se rotan cada 90 días. | Escaneo de puertos desde fuera: ningún puerto abierto en la VPS aledaña. |
| `SPEC-CORE-76.R14` | **Worker sin estado.** El snapshot y los resultados solo existen en memoria del worker. Sistema de archivos de solo lectura con `tmpfs`; logs sin montos, CUIL ni identificadores de empleado. Si el worker muere a mitad de corrida, el reintento recalcula todo y la escritura de resultados es idempotente por `run_id` y recibo. | Test: resultado enviado dos veces queda una sola vez. Revisión del compose: `read_only: true`. |
| `SPEC-CORE-76.R15` | **Cifrado en reposo.** Snapshots y resultados se guardan en Postgres cifrados con AES-256-GCM con la clave del Native Vault. El snapshot se purga a las 72 h de terminada la corrida. Los resultados se conservan `PAYROLL_RESULTS_RETENTION_DAYS` (por defecto 400, para cubrir el año fiscal de Ganancias y las explicaciones de SPEC-CORE-77) y luego se purgan. | Test: la columna no contiene JSON legible; job de purga borra lo vencido. |
| `SPEC-CORE-76.R16` | **Reparto entre tenants.** Cada worker calcula una corrida a la vez con todos sus núcleos (SPEC-CORE-75.R18). Un tenant no tiene más de una corrida `running` mientras haya otros tenants en cola. Orden por fecha de creación. | Test: con dos tenants en cola, el segundo empieza antes que la segunda corrida del primero. |
| `SPEC-CORE-76.R17` | **Sin worker disponible.** La corrida queda en `queued`. Si pasa `PAYROLL_QUEUE_ALERT_MINUTES` (por defecto 10), alerta. `PAYROLL_INLINE_FALLBACK` (por defecto `false`) permite que el rol `api` calcule con concurrencia 1 para no ahogar al chat. | Test con la variable en `false` y en `true`. |
| `SPEC-CORE-76.R18` | **Escala horizontal y despliegue.** Se puede tener más de un worker, en uno o varios hosts, sin cambios de código (R11). Ante `SIGTERM` el worker termina la corrida si le falta menos que el plazo de apagado, o libera el lease (SPEC-CORE-73.R10). La VPS aledaña se actualiza con un script propio en `deploy/`, igual que `levantar_vps.sh`. | Test de apagado: el lease se libera y otra instancia retoma. |
| `SPEC-CORE-76.R19` | **Métricas.** `aipods_payroll_queue_depth`, `aipods_payroll_queue_age_seconds`, `aipods_payroll_run_seconds` y `aipods_payroll_worker_heartbeat_timestamp`, sin etiqueta de tenant. | Test del collector. |

### 2.4 Contrato del lado Odoo

Lo implementa el repo `martinllanos/oo_l10n_hr_payroll` con su propia spec. Acá queda lo que el core espera.

| ID | Requisito | Verificación |
|---|---|---|
| `SPEC-CORE-76.R20` | **Un snapshot por corrida.** Odoo arma una corrida por `hr.payslip.run`, con los acumulados del año ya sumados, y la envía en una sola petición. Consulta el estado o recibe el webhook, baja los resultados paginados y escribe las líneas en bloque. | Prueba de punta a punta con una corrida de 1.000 recibos. |
| `SPEC-CORE-76.R21` | **Respaldo local.** Odoo conserva el cálculo local como opción por compañía, para operar si el core no responde. `saas_core_provider` sale del camino del cálculo. | Revisión del módulo Odoo. |

---

## 3. Arquitectura

```mermaid
graph LR
    Odoo[Odoo del cliente] -->|POST corrida, JWT payroll_service| Traefik
    subgraph Principal["Servidor principal"]
        Traefik --> API[core rol api]
        API --> PG[(Postgres: corridas cifradas, tablas, cuota)]
        API --> Chat[chat y otros pods]
    end
    subgraph Aledana["VPS aledaña, sin puertos públicos"]
        W1[core rol payroll-worker]
    end
    W1 -->|mTLS por red privada: claim, snapshot, resultados| API
    API -->|webhook firmado| Odoo
```

---

## 4. Escenarios de Aceptación (Gherkin BDD)

```gherkin
Feature: Corridas de nómina procesadas en una VPS aledaña

  Scenario: Corrida aceptada y calculada fuera del servidor principal
    Given una cuenta payroll_service del tenant ACME atada a su base Odoo
    When Odoo envía una corrida de 1000 recibos
    Then el core responde HTTP 202 con un run_id
    And un worker de la VPS aledaña toma la corrida por la API interna
    And el rol api del servidor principal no ejecuta el cálculo
    And Odoo recibe el webhook firmado al terminar

  Scenario: Reenvío idempotente
    Given una corrida aceptada con Idempotency-Key K
    When Odoo reenvía el mismo cuerpo con la clave K
    Then el core devuelve el mismo run_id sin crear otra corrida

  Scenario: Worker que se cae a mitad de corrida
    Given un worker con una corrida en running
    When el worker deja de renovar el lease durante 5 minutos
    Then otro worker toma la corrida y la recalcula completa
    And cada recibo queda guardado una sola vez

  Scenario: Sin workers disponibles
    Given ningún worker activo y PAYROLL_INLINE_FALLBACK=false
    When Odoo envía una corrida
    Then la corrida queda en queued
    And a los 10 minutos se dispara una alerta

  Scenario: Cuota agotada
    Given un tenant con 500 recibos disponibles en el mes
    When Odoo envía una corrida de 800 recibos
    Then el sistema responde HTTP 403 quota_exceeded con el saldo

  Scenario: Base Odoo clonada
    Given una cuenta atada al database.uuid U1
    When llega una corrida con X-Odoo-DB-UUID U2
    Then el sistema responde HTTP 403 y registra payroll.clone_suspected
```

---

## 5. Plan de Implementación

1. Migración de `payroll_runs`, cuota e idempotencia; API pública de corridas con rol `all`.
2. Cuenta de servicio y pantalla en el portal del cliente.
3. Roles del binario, API interna con mTLS, claim con lease y purga.
4. VPS aledaña: red privada, compose de solo lectura y script de despliegue en `deploy/`.
5. Prueba de carga con 10.000 recibos midiendo que el p95 del chat en el servidor principal no cambia.

---

## 6. Preguntas Abiertas

1. Cola: Postgres con `SKIP LOCKED` (propuesto) o NATS JetStream como dice la Etapa 2 del roadmap. NATS ya corre en el VPS sin uso, pero exponerlo a otro host suma un servicio que asegurar.
2. Dónde corre la VPS aledaña (decisión D1 del roadmap): otra VPS ARM del mismo proveedor, en la misma región, para usar la red privada.
3. Retención de resultados: si 400 días alcanza o algún cliente necesita más (las obligaciones previsionales se conservan 10 años, pero eso lo guarda Odoo).
