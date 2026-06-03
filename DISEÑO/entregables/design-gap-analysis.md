# Análisis de brechas — Diseño DRAFT

Revisión del **`[Roiback] - Diseño DRAFT (Gemini CLI).md`** contrastado **únicamente** contra dos fuentes: (a) **consistencia interna** del propio Diseño y (b) el **`[Roiback] - Discovery DRAFT (Notebook LM).md`**. No se usan sesiones, AS-IS, CSVs ni `campos_dwh.csv` (pueden no ser fiables). La columna **📌 Base** indica el origen del conflicto: secciones del Diseño en choque (*interno*) y/o *Discovery*.

> ⚠️ Cambio respecto a la versión anterior: se **descarta** la objeción a "un submodelo ARIMA por hotel" — el Discovery §2.3.2 lo **exige** explícitamente ("ajustado a las particularidades… de **cada hotel individual**"), así que `TIME_SERIES_ID_COL = id_hotel` está alineado, no es una brecha. Varias preguntas se han re-fundamentado sobre contradicciones internas del documento.

- **Datos → Belén Torres** (`belen.torres@devoteam.com`) · **IA/ML → José Ortuño** (`jose.ortuno@devoteam.com`) · **Infra/Arq./DevOps/Seguridad/FinOps → Juan Ezquerro** (`juan.ezquerro@devoteam.com`)
- Severidad: 🔴 Crítica · 🟠 Alta · 🟡 Media

---

## 🗄️ Datos — Belén Torres · `belen.torres@devoteam.com`

| § DRAFT | Sev | Pregunta | 📌 Base |
|---|---|---|---|
| 4.4.2 | 🔴 | La tabla de §4.4.2 particiona `t_fact_bookings_g` por `reservation_date` y `t_fact_web_traffic_conversion_g` por `event_date`, pero §4.2.1 (carga incremental por `modification_timestamp`/`fecha_modificacion`), §4.3.1 ("fecha de modificación como campo de partición") y la propia **Guía de Diseño** de §4.4.2 ("se utilizarán los campos de fecha de modificación") dicen lo contrario. ¿Cuál es el campo de partición definitivo y coherente con la carga incremental? | Interno: §4.4.2 tabla ↔ §4.2.1 / §4.3.1 / §4.4.2 Guía |
| 2.6.2 | 🟠 | §2.6.2 asume que "los datos en la capa raw de Roiback son de **calidad suficiente**" y §2.6.1/§4.2.3/§5.5.4 difieren las reglas de calidad a "básicas/implementación". El Discovery identifica la **calidad/inconsistencia del dato como el punto de dolor central** (§4.3 "grave deficiencia", §6.2). ¿Qué mínimos de calidad se comprometen en el MVP antes de alimentar modelos y dashboards? | Discovery §4.3/§6.2 ↔ Diseño §2.6.2 |
| 4.5.1 / 4.5.6 | 🟠 | El agente lista `t_dim_customer_segment_g` como fuente certificada (§4.5.6, §4.5.1 punto 4), pero esa dimensión **no aparece** entre los orígenes Gold del pipeline ML (§4.5.1 punto 1) ni se define su origen en el documento, y §2.3 marca el segmento *loyalty/directo* como clave para detectar anomalías. ¿De dónde sale y cómo se construye esa dimensión? | Interno: §4.5.6 ↔ §4.5.1 |
| 2.4 / 3.3.1 | 🟡 | §2.4 incluye "**disponibilidad**" y "**paridad de precios**" en la Centralización del Diagnóstico (Discovery §3.2.1 los lista como fuentes THN/GHA), pero no hay tabla de origen para ellos en §3.3.1/§4.3.1 y el MVP se limita a BW/TW/cancelaciones (§2.3). ¿Están dentro del MVP? Si sí, ¿fuente? Si no, retirarlos de §2.4. | Interno: §2.4 ↔ §2.3/§3.3.1 · Discovery §3.2.1 |
| 4.3.4 / 4.5.6 | 🟡 | Incoherencia sobre qué se materializa: §4.3.4 lista Platinum = "Modelo Anomalías \| **Todos los análisis de cuentas**", pero §4.5.6 dice que el agente resuelve BW/TW/cancelaciones con **Verified Queries sobre Gold**. ¿Qué análisis se materializan como tabla Platinum y cuáles se calculan como query? | Interno: §4.3.4 ↔ §4.5.1/§4.5.6 |

---

## 🤖 IA / ML — José Ortuño · `jose.ortuno@devoteam.com`

| § DRAFT | Sev | Pregunta | 📌 Base |
|---|---|---|---|
| 4.5.4 | 🔴 | §4.5.4.2 excluye del MVP el cruce contra budget alegando que "**Roiback no posee repositorio ni formato estandarizado de budget**", pero §3.3.1 lista "**Comparativa vs budget a nivel de cadena — consolidados en BigQuery**" como dato disponible, §2.3 contempla la comparativa contra objetivos, y **UC-02 (Alta)** pide el análisis "comparado con… objetivos de este año". ¿Se incluye el cruce contra budget o se renuncia a UC-02 tal como está definido? | Interno: §4.5.4 ↔ §3.3.1/§2.3 · Discovery UC-02 |
| 4.5.2 / 4.5.5 | 🟠 | No hay definición accionable de "anomalía": §4.5.2 deja el umbral "establecido en la consulta" **sin valor** y §4.5.5 remite a una tabla de parametrización sin criterio; no se define método de validación/backtesting. Siendo el documento una "guía prescriptiva… sin ambigüedades" (§1.2), ¿cuál es el umbral concreto y cómo se valida el acierto del modelo? | Interno: §4.5.2/§4.5.5 ↔ §1.2 |
| 4.5.4 | 🟠 | §4.5.4 fija Looker como canal pero relega el **horizonte temporal** y el ajuste por *lead time* a "líneas de estudio futuras **no vinculantes**" (§4.5.4.3), mientras UC-02 y el nombre del proyecto piden proyección a futuro. ¿Qué horizonte y granularidad entrega el MVP? | Interno: §4.5.4.3 ↔ §2.3 · Discovery UC-02 |
| 4.5.3 | 🟠 | Contradicción interna: §4.5.3 (intro) dice que el clúster "analiza **variables geográficas**", pero la tabla de features (§4.5.3 punto 2) **excluye** país, zona y lat/long del entrenamiento ("solo para mapeo"). El Discovery §2.3.1 admite "**destino**" como criterio. ¿Entra o no la geografía como feature? Congelar la lista. | Interno: §4.5.3 intro ↔ §4.5.3 tabla · Discovery §2.3.1 |
| 4.5.1 / 4.5.3 | 🟡 | El 2º ARIMA sobre la "desviación al clúster" se presenta como pipeline en §4.5.1 y §4.5.3.B ("se despliega un modelo…"), pero §4.5.3.C lo marca como "**opción avanzada a explorar**". ¿Está dentro del MVP o es evolución? (afecta a coste y a la dependencia con los parámetros del 1er ARIMA). | Interno: §4.5.1/§4.5.3.B ↔ §4.5.3.C |
| 4.5.1 | 🟡 | §4.5.1 punto 3 titula la capa "alertas en **tiempo real**", pero §3.3.2 y §4.2.1 fijan **batch 1-2 veces/día**. Alinear el título con la cadencia real. | Interno: §4.5.1 ↔ §3.3.2/§4.2.1 |

---

## 🏗️ Infra / Arquitectura / DevOps / Seguridad / FinOps — Juan Ezquerro · `juan.ezquerro@devoteam.com`

| § DRAFT | Sev | Pregunta | 📌 Base |
|---|---|---|---|
| 8.1 | 🔴 | §8.1 solo estima BigQuery (10 TB ~300€) y Workflows (~1€), **omitiendo todo lo que el propio diseño define**: BQML (ARIMA por ~2200 hoteles, K-Means semanal), Gemini vía Cloud Run/Cloud Tasks (enriquecimiento por anomalía), agente conversacional, Dataplex y almacenamiento (9M reservas + 7 TB GA4, §3.3.1). El Discovery no aporta baseline (§5 "No aplica"). ¿Estimación realista o marcar §8.1 como pendiente en vez de una cifra que parece cerrada? | Interno: §8.1 ↔ §4.5/§3.3.1 · Discovery §5 |
| 5.4.1 / 5.4.3 | 🔴 | La sección de red está en **plantilla AWS**: `eu-west-1a/b`, `Redshift`, `Lambda`, `NACLs`, `Security Groups`, puerto 5432, con marcadores literales `#Eliminar o reemplazar#`, en un proyecto **100% GCP**. Reescribir en GCP (VPC, Private Google Access/PSC, firewall VPC) cumpliendo §2.5 (sin IPs públicas). ¿CIDR, región y mecanismo de acceso privado a BigQuery? | Interno: §5.4.1/§5.4.3 ↔ §2.5/§3-4 (GCP) |
| 5.4.2 / 5.2 / 5.3 | 🔴 | §5.4.2 (VPN/Interconnect on-premise), §5.3.1 (IPsec on-prem), §5.2.1 (WIF "para servidores On-Premise") y §5.2.3 (secretos **Oracle ERP** y **SFTP**) asumen orígenes on-premise, pero §2.6.1 ("no se diseñará ingesta, se consume directo del DWH de Roiback") y §3.3.1 ("la raw ya está en BigQuery") los **excluyen**. ¿Hay fuentes on-premise reales en alcance, o es residuo de plantilla a eliminar? | Interno: §5.4.2/§5.2/§5.3 ↔ §2.6.1/§3.3.1 |
| 2.6.3 / 5.6.1 | 🟠 | §2.6.3 y §5.6.1 fijan doble región (EU multirregión hasta Gold; europe-west1 para ML), lo que implica mover datos entre regiones — con GA4 de **7 TB** (§3.3.1) — pero el documento no define qué se replica, con qué mecanismo ni a qué coste. ¿Cómo se resuelve el movimiento cross-region? | Interno: §2.6.3/§5.6.1 ↔ §3.3.1 |
| 6.3.1 / 6.3.2 | 🟡 | §6.3.1 deja Monorepo/Multi-repo y §6.3.2 GitHub Flow/Gitflow/Trunk-Based como placeholders (`#elegir#`) con un diagrama Gitflow (develop/release/hotfix), pese a que §3.4 ya elige **Atlantis** (opera mejor en monorepo) y la plataforma es **GitLab** (§6.3.1) — aunque §6.3.2/§5.2.1 citan "GitHub". ¿Monorepo + estrategia de ramas definitiva? | Interno: §6.3.1/§6.3.2 ↔ §3.4 |
| 5.2.1 | 🟡 | §5.2.1 deja la federación de usuarios como placeholder `#G SUITE / AZURE AD / Okta#`. ¿IdP concreto para cerrar la sección (y confirmar MFA obligatoria)? | Interno: §5.2.1 (placeholder) |

---

> **Nota transversal:** el documento se declara "guía **prescriptiva**… sin ambigüedades ni bloqueos" (§1.2) y registra "decisiones críticas" (§3.4), pero conserva numerosos placeholders `#…#` sin resolver (§4.2.4 nomenclatura, §5.2.1, §5.3.x, §5.4 completo, §6.3.x) y apartados marcados "aún queda pendiente/por definir" (§4.2.4 canal Slack, §6.4.4 matriz de severidad, §8.2 presupuestos, §8.3 cuotas). Conviene cerrarlos o marcarlos explícitamente como TBD antes de la aprobación contractual (§1.2, paso 1 de §9).

> **Resumen de severidad:** 5 críticas (partición de hechos, exclusión de budget vs UC-02, estimación de costes, red en plantilla AWS, conectividad on-premise fuera de alcance), 6 altas, 6 medias. Todas se sostienen sobre contradicciones internas del Diseño o contra el Discovery.

---

## 💬 Comentarios para el documento

Texto listo para pegar como comentario en cada punto del DRAFT. El comentario empieza en la mención `@…` (para notificar al responsable); la **etiqueta en negrita** indica la sección donde anclarlo.

### Datos — `@belen.torres@devoteam.com`

- **§4.4.2** — @belen.torres@devoteam.com la tabla de particionamiento muestra `t_fact_bookings_g` por `reservation_date` y `t_fact_web_traffic_conversion_g` por `event_date`, pero §4.2.1, §4.3.1 y la propia Guía de Diseño de §4.4.2 dicen "fecha de modificación". ¿Cuál es el campo de partición definitivo y coherente con la carga incremental?
- **§2.6.2** — @belen.torres@devoteam.com se asume que la raw de Roiback es "de calidad suficiente" y se difieren las reglas de calidad, pero el Discovery marca la calidad del dato como el dolor central del proyecto. ¿Qué mínimos de calidad fijamos en el MVP antes de alimentar modelos y dashboards?
- **§4.5.6** — @belen.torres@devoteam.com el agente cita `t_dim_customer_segment_g` como fuente certificada, pero esa dimensión no está entre los orígenes Gold del pipeline ML (§4.5.1) ni se define su origen en el documento. ¿De dónde sale y cómo se construye?
- **§2.4** — @belen.torres@devoteam.com se incluye "disponibilidad" y "paridad de precios" en la centralización del diagnóstico, pero no hay tabla de origen para ellas (§3.3.1/§4.3.1) y el MVP se limita a BW/TW/cancelaciones. ¿Entran en el MVP (con qué fuente) o las retiramos?
- **§4.3.4** — @belen.torres@devoteam.com incoherencia sobre qué se materializa: aquí Platinum = "todos los análisis de cuentas", pero §4.5.6 dice que el agente resuelve BW/TW/cancelaciones con Verified Queries sobre Gold. ¿Qué se materializa como tabla Platinum y qué se calcula como query?

### IA/ML — `@jose.ortuno@devoteam.com`

- **§4.5.4 (budget)** — @jose.ortuno@devoteam.com se excluye el cruce contra budget por "falta de origen", pero §3.3.1 lista "Comparativa vs budget a nivel de cadena — consolidados en BigQuery" y UC-02 pide comparar contra "objetivos de este año". ¿Incluimos el cruce contra budget o renunciamos a UC-02 tal como está?
- **§4.5.2** — @jose.ortuno@devoteam.com el umbral de anomalía queda "establecido en la consulta" sin valor y §4.5.5 remite a una parametrización sin criterio; tampoco hay método de validación/backtesting. ¿Fijamos el umbral concreto y cómo validamos el acierto del modelo?
- **§4.5.4 (horizonte)** — @jose.ortuno@devoteam.com el horizonte de forecasting y el ajuste por lead time quedan como "estudio futuro no vinculante", pero UC-02 pide proyección a futuro. ¿Qué horizonte y granularidad entrega el MVP?
- **§4.5.3** — @jose.ortuno@devoteam.com la intro dice que el clúster "analiza variables geográficas" pero la tabla de features excluye país/zona/lat-long del entrenamiento ("solo para mapeo"). ¿Entra o no la geografía como feature? Conviene congelar la lista.
- **§4.5.3.B** — @jose.ortuno@devoteam.com el 2º ARIMA sobre la "desviación al clúster" se presenta como pipeline (también en §4.5.1), pero §4.5.3.C lo marca como "opción a explorar". ¿Está dentro del MVP o es evolución?
- **§4.5.1** — @jose.ortuno@devoteam.com la capa se titula "alertas en tiempo real", pero §3.3.2/§4.2.1 fijan batch 1-2 veces/día. ¿Ajustamos el título a la cadencia real?

### Infra/DevOps/Seguridad/FinOps — `@juan.ezquerro@devoteam.com`

- **§8.1** — @juan.ezquerro@devoteam.com la estimación solo cubre BigQuery y Workflows, omitiendo lo que el propio diseño define (BQML por ~2200 hoteles, Gemini en Cloud Run/Tasks, agente conversacional, Dataplex, 9M reservas + 7 TB GA4). ¿Estimación realista o marcamos §8.1 como pendiente en vez de una cifra que parece cerrada?
- **§5.4.1** — @juan.ezquerro@devoteam.com la red está descrita con terminología AWS (eu-west-1a, Redshift, Lambda, NACLs, puerto 5432) y marcadores `#Eliminar o reemplazar#`, en un proyecto GCP. ¿Reescribimos en GCP (VPC, Private Google Access/PSC, firewall VPC) y defines CIDR/región/acceso privado a BigQuery?
- **§5.4.2** — @juan.ezquerro@devoteam.com este apartado (y §5.3.1 IPsec, §5.2.1 WIF on-prem, §5.2.3 secretos Oracle ERP/SFTP) asume orígenes on-premise, pero §2.6.1 y §3.3.1 dicen que no hay ingesta (la raw ya está en BigQuery). ¿Hay fuentes on-premise reales en alcance o lo eliminamos como residuo de plantilla?
- **§5.6.1** — @juan.ezquerro@devoteam.com la doble región (EU multirregión hasta Gold; europe-west1 para ML) implica mover datos entre regiones — con GA4 de 7 TB — pero no se define qué se replica, cómo ni a qué coste (también §2.6.3). ¿Cómo resolvemos el cross-region?
- **§6.3.2** — @juan.ezquerro@devoteam.com Monorepo/Multi-repo (§6.3.1) y GitHub Flow/Gitflow/Trunk están como placeholders con un diagrama Gitflow, aunque §3.4 ya elige Atlantis y la plataforma es GitLab. ¿Confirmamos monorepo + estrategia de ramas definitiva?
- **§5.2.1** — @juan.ezquerro@devoteam.com la federación de usuarios queda como `#G SUITE / AZURE AD / Okta#`. ¿Qué IdP concreto cerramos (y mantenemos MFA obligatoria)?
