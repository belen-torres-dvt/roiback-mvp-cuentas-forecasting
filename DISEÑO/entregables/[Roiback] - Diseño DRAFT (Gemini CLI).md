# 

# 

# 

# Roiback 

# \- 

# MVP Análisis 

# Cuentas y Forecasting

## 

## Diseño

**Hoja de control**

**Control de documentación**

|  |  |
| :---- | :---- |
| **Document Code** | \[Roiback\] \- MVP Análisis Cuentas y Forecasting \- Entregable diseño |
| **Preparado por:** | Belén Torres José Ortuño Juan Ezquerro |
| **Fecha** | \#\#dd/mm/yyyy\# |

**Control de versiones**

| Versión | Autor | Fecha | Comentarios |
| :---- | :---- | :---- | :---- |
| v1.0.0 | Belén Torres José Ortuño Juan Ezquerro | 16 Jan 2026 | Plantilla entregable Diseño |
|  |  |  |  |
|  |  |  |  |

**Control de revisión y aprobación**

|  | Nombre | Fecha | Firma |
| :---- | :---- | :---- | :---- |
| **Revisado por** |  |  |  |
| **Aprobado por** |  |  |  |

## 

## Índice

**[1\. Introducción y contexto	7](#1.-introducción-y-contexto)**

[1.1. Contexto y antecedentes	7](#1.1.-contexto-y-antecedentes)

[1.2. Propósito del documento	7](#1.2.-propósito-del-documento)

[**2\. Alcance del proyecto	8**](#2.-alcance-del-proyecto)

[2.1. Objetivos estratégicos	8](#2.1.-objetivos-estratégicos)

[2.2. Puntos de dolor que resuelve	8](#2.2.-puntos-de-dolor-que-resuelve)

[2.3. Casos de uso prioritarios	9](#2.3.-casos-de-uso-prioritarios)

[2.4. Requisitos funcionales	11](#2.4.-requisitos-funcionales)

[2.5. Requisitos técnicos (no funcionales)	12](#2.5.-requisitos-técnicos-\(no-funcionales\))

[2.6. Exclusiones, supuestos y limitaciones	13](#2.6.-exclusiones,-supuestos-y-limitaciones)

[2.6.1. Exclusiones	13](#2.6.1.-exclusiones)

[2.6.2. Supuestos	13](#2.6.2.-supuestos)

[2.6.3. Limitaciones técnicas	14](#2.6.3.-limitaciones-técnicas)

[**3\. Diseño de arquitectura a alto nivel	14**](#3.-diseño-de-arquitectura-a-alto-nivel)

[3.1. Principios de arquitectura	14](#3.1.-principios-de-arquitectura)

[3.1.1. Escalabilidad	14](#3.1.1.-escalabilidad)

[3.1.2. Diseño de seguridad	14](#3.1.2.-diseño-de-seguridad)

[3.1.3. Automatización	15](#3.1.3.-automatización)

[3.1.4. Observabilidad	15](#3.1.4.-observabilidad)

[3.2. Diagrama de arquitectura	16](#3.2.-diagrama-de-arquitectura)

[3.3. Descripción de componentes	18](#3.3.-descripción-de-componentes)

[3.3.1. Capa de ingesta y orígenes	18](#3.3.1.-capa-de-ingesta-y-orígenes)

[3.3.2. Capa de procesamiento y lógica de negocio	19](#3.3.2.-capa-de-procesamiento-y-lógica-de-negocio)

[3.3.3. Capa de persistencia y almacenamiento	19](#3.3.3.-capa-de-persistencia-y-almacenamiento)

[3.3.4. Capa de consumo	20](#3.3.4.-capa-de-consumo)

[3.4. Decisiones de diseño	21](#3.4.-decisiones-de-diseño)

[**4\. Diseño técnico detallado y flujos de datos	22**](#4.-diseño-técnico-detallado-y-flujos-de-datos)

[4.1. Stack tecnológico	22](#4.1.-stack-tecnológico)

[4.2. Diseño de data pipelines	23](#4.2.-diseño-de-data-pipelines)

[4.2.1. Estrategia de carga de datos	23](#4.2.1.-estrategia-de-carga-de-datos)

[4.2.2. Estrategia de transformación de datos	24](#4.2.2.-estrategia-de-transformación-de-datos)

[4.2.3. Estrategia de calidad del dato	26](#4.2.3.-estrategia-de-calidad-del-dato)

[4.2.4. Estrategia de orquestación de datos	27](#4.2.4.-estrategia-de-orquestación-de-datos)

[4.3. Arquitectura de Datos	29](#4.3.-arquitectura-de-datos)

[4.3.1 Capa Bronze	29](#4.3.1-capa-bronze)

[4.3.2 Capa Silver	30](#4.3.2-capa-silver)

[4.3.3 Capa Gold	31](#4.3.3-capa-gold)

[4.3.4 Capa Platinum	31](#4.3.4-capa-platinum)

[4.4. Modelo de datos físico y optimización	32](#4.4.-modelo-de-datos-físico-y-optimización)

[4.4.1. Diagrama de Entidad-Relación (ERD)	32](#4.4.1.-diagrama-de-entidad-relación-\(erd\))

[4.4.2. Estrategia de Historización (SCD)	33](?tab=t.0#heading=h.ypsf6ownurmr)

[4.4.3 Estrategia de particionamiento y clustering	35](#4.4.2-estrategia-de-particionamiento-y-clustering)

[**5\. Seguridad, gobierno y cumplimiento	36**](#5.-seguridad,-gobierno-y-cumplimiento)

[5.1. Organización de recursos y jerarquía	37](#5.1.-organización-de-recursos-y-jerarquía)

[5.2. Gestión de identidades y accesos a datos	38](#5.2.-gestión-de-identidades-y-accesos-a-datos)

[5.2.1 Estrategia de autenticación	38](#5.2.1-estrategia-de-autenticación)

[5.2.2. Matriz de roles y permisos	39](#5.2.2.-matriz-de-roles-y-permisos)

[5.2.3. Gestión de secretos y credenciales	39](#5.2.3.-gestión-de-secretos-y-credenciales)

[5.2.4. Seguridad granular del dato	40](#5.2.4.-seguridad-granular-del-dato)

[5.2.4. Protocolo de acceso de emergencia (glass breaker)	40](?tab=t.0#heading=h.v70lp570ebog)

[5.3. Estrategias de cifrado	41](#5.3.-estrategias-de-cifrado)

[5.3.1. Cifrado en tránsito	41](#5.3.1.-cifrado-en-tránsito)

[5.3.2. Cifrado en reposo	42](#5.3.2.-cifrado-en-reposo)

[5.3.3. Gestión de claves de cifrado (KMS)	42](#5.3.3.-gestión-de-claves-de-cifrado-\(kms\))

[5.4. Seguridad de red y perímetro	42](#5.4.-seguridad-de-red-y-perímetro)

[5.4.1. Arquitectura de red	43](#5.4.1.-arquitectura-de-red)

[5.4.2. Conectividad híbrida	43](#5.4.2.-conectividad-híbrida)

[5.4.3. Seguridad de red y controles	44](#5.4.3.-seguridad-de-red-y-controles)

[5.5. Gobierno del dato	45](#5.5.-gobierno-del-dato)

[5.5.1. Gestión de metadatos y catálogo de datos	46](#5.5.1.-gestión-de-metadatos-y-catálogo-de-datos)

[5.5.2. Glosario de negocio	48](#5.5.2.-glosario-de-negocio)

[5.5.3.Linaje de datos y trazabilidad	48](#5.5.3.linaje-de-datos-y-trazabilidad)

[5.5.4. Perfilado estadístico y calidad del dato	48](#5.5.4.-perfilado-estadístico-y-calidad-del-dato)

[5.5.5. Políticas de ciclo de vida	50](?tab=t.0#heading=h.blwwxu3r15i9)

[5.6. Cumplimiento y normativas	51](#5.6.-cumplimiento-y-normativas)

[5.6.1. Residencia y soberanía del dato	51](#5.6.1.-residencia-y-soberanía-del-dato)

[5.6.2. Matriz de cumplimiento normativo	51](#5.6.2.-matriz-de-cumplimiento-normativo)

[**6\. Estrategia operativa (DevOps)	52**](#6.-estrategia-operativa-\(devops\))

[6.1. Estándares y prácticas de ingeniería	52](#6.1.-estándares-y-prácticas-de-ingeniería)

[6.1.1. Convenciones de nomenclatura	52](#6.1.1.-convenciones-de-nomenclatura)

[6.1.1.1 Recursos cloud (infrastructura)	52](#6.1.1.1-recursos-cloud-\(infrastructura\))

[6.1.1.2 Objetos de Datos	53](#6.1.1.2-objetos-de-datos)

[6.2. Infraestructura como código (IaC)	53](#6.2.-infraestructura-como-código-\(iac\))

[6.2.1. Estrategia y herramientas	54](#6.2.1.-estrategia-y-herramientas)

[6.2.2. Gestión del Estado	54](#6.2.2.-gestión-del-estado)

[6.2.3. Modularización y reutilización	54](#6.2.3.-modularización-y-reutilización)

[6.3. Estrategia de CI/CD y gestión de versiones	54](#6.3.-estrategia-de-ci/cd-y-gestión-de-versiones)

[6.3.1. Control de versiones	54](#6.3.1.-control-de-versiones)

[6.3.2. Estrategia de branching (flujo de trabajo)	55](#6.3.2.-estrategia-de-branching-\(flujo-de-trabajo\))

[6.3.3. Pipeline de CI/CD	56](#6.3.3.-pipeline-de-ci/cd)

[6.4. Observabilidad	56](#6.4.-observabilidad)

[6.4.1. Definición de métricas	56](#6.4.1.-definición-de-métricas)

[6.4.1.1 Métricas operativas	57](#6.4.1.1-métricas-operativas)

[6.4.1.2 Métricas de calidad del dato	57](#6.4.1.2-métricas-de-calidad-del-dato)

[6.4.1.2 Métricas de infrastructura	58](#6.4.1.2-métricas-de-infrastructura)

[6.4.2. Estrategia de monitorización y dashboards	58](#6.4.2.-estrategia-de-monitorización-y-dashboards)

[6.4.3. Estrategia de logging	59](#6.4.3.-estrategia-de-logging)

[**7\. Estrategia de validación y pruebas	60**](#7.-estrategia-de-validación-y-pruebas)

[7.1. Pruebas unitarias	60](#7.1.-pruebas-unitarias)

[7.2. Pruebas de integración	60](#7.2.-pruebas-de-integración)

[7.3. Pruebas de calidad del dato	60](#7.3.-pruebas-de-calidad-del-dato)

[7.4. Pruebas de carga y rendimiento	61](#7.4.-pruebas-de-carga-y-rendimiento)

[7.5. Pruebas de seguridad y acceso	61](#7.5.-pruebas-de-seguridad-y-acceso)

[7.6. Pruebas de aceptación de usuario (UAT)	61](#7.6.-pruebas-de-aceptación-de-usuario-\(uat\))

[**8\. Estrategia FinOps	61**](#8.-estrategia-finops)

[8.1. Estimación de costes	61](#8.1.-estimación-de-costes)

[8.2. Política de presupuestos y gobernanza financiera	62](#8.2.-política-de-presupuestos-y-gobernanza-financiera)

[8.3. Gestión de límites de consumo y cuotas	63](#8.3.-gestión-de-límites-de-consumo-y-cuotas)

[8.3.1. Límites de coste por usuario y proyecto	63](?tab=t.0#heading=h.iwoxj2ssu3x2)

[8.3.2. Cuotas técnicas del proveedor (capacity planning)	64](?tab=t.0#heading=h.wm6lidai07bi)

[**9\. Conclusiones y próximos pasos	65**](#9.-conclusiones-y-próximos-pasos)

[**About Devoteam	66**](#about-devoteam)

# **1\. Introducción y contexto** {#1.-introducción-y-contexto}

## 1.1. Contexto y antecedentes {#1.1.-contexto-y-antecedentes}

El presente proyecto *Análisis Cuentas y Forecasting* para *Roiback* se ha estructurado en tres fases estratégicas consecutivas. Tras la finalización de la **Fase de Discovery**, donde se levantaron los hallazgos de la situación actual, el proyecto entra ahora en la **Fase de Diseño**, donde se define la arquitectura técnica y funcional futura.

Este documento toma como punto de partida el entregable previamente aprobado:

* [**Discovery**](https://docs.google.com/document/d/1DItuv4EETLiNXKj2cHaQzvVv35Ljhy-erYH8QWMqVd4/edit?usp=sharing)**:** Que detalla el inventario de datos, procesos actuales y deuda técnica existente.

La coherencia entre este análisis previos y el diseño técnico presentado a continuación será la base para garantizar el éxito de la implementación.

## 1.2. Propósito del documento {#1.2.-propósito-del-documento}

El objetivo de este documento es **definir la arquitectura técnica** y el **diseño detallado de la solución de datos** para el proyecto *Análisis Cuentas y Forecasting*. A partir de los hallazgos validados en la fase de Discovery, este entregable traduce los requisitos de negocio en especificaciones técnicas (TO-BE), estableciendo los patrones, herramientas y modelos necesarios para la construcción de la plataforma.

En este sentido, este documento actúa como **guía prescriptiva** para el equipo de desarrollo y cumple con los siguientes objetivos fundamentales:

* **Validación Contractual**: Servir como base para la aprobación técnica por parte de *Roiback*, asegurando la alineación antes del inicio de la construcción.

* **Definición de Arquitectura Objetivo (*TO-BE*)**: Establecer el diseño detallado de la nueva plataforma, incluyendo componentes, tecnologías, flujos de datos y estándares de ingeniería.

* **Guía de Implementación**: Actuar como plan técnico para que el equipo de ingeniería ejecute el desarrollo sin ambigüedades ni bloqueos.

* **Base Documental**: Servir como documento de referencia durante todo el ciclo de vida del proyecto para garantizar la mantenibilidad futura.

En esencia, este documento abarca el diseño técnico del proyecto *Análisis Cuentas y Forecasting*, cubriendo desde el nivel conceptual hasta el detalle de implementación a alto nivel alineado con las prioridades estratégicas de *Roiback*.

# **2\. Alcance del proyecto**  {#2.-alcance-del-proyecto}

Esta sección establece los límites y expectativas del proyecto *Análisis Cuentas y Forecasting*. Su propósito es traducir las necesidades de negocio levantadas durante la fase de Discovery en definiciones técnicas claras, asegurando que todos los involucrados compartan una visión unificada sobre qué se va a entregar, por qué es necesario y bajo qué condiciones operará.

## 2.1. Objetivos estratégicos {#2.1.-objetivos-estratégicos}

Esta sección conecta el proyecto técnico con los objetivos estratégicos de *Roiback*, definiendo el porqué de alto nivel y el impacto esperado en el negocio.

* **Optimización Operativa:** Reducir el esfuerzo manual y el tiempo invertido en los análisis diarios de rendimiento, haciéndolos mucho más eficientes.  
* **Estandarización y Gobierno del Dato:** Definir un modelo de indicadores y métricas comunes para que toda la organización hable el mismo idioma y tenga una interpretación clara y compartida.  
* **Gestión Proactiva:** Modificar el flujo de trabajo hacia un modelo proactivo y anticipativo, donde los fallos se detecten mediante alertas tempranas en lugar de análisis reactivos.  
* **Escalabilidad:** Poder realizar este análisis de forma escalable sobre las más de 600 cuentas y 2200 propiedades, detectando problemas incluso a nivel específico de un único hotel dentro de una cadena.  
  

## 2.2. Puntos de dolor que resuelve {#2.2.-puntos-de-dolor-que-resuelve}

Esta sección enumera los problemas y fricciones actuales detectadas durante la fase de Discovery que el presente diseño resuelve:

* **Operativos** (Procesos Reactivos y Subjetivos): El diagnóstico actual recae exclusivamente en personal intentando navegar por plataformas inconexas. Los problemas de ventas se abordan después de que se solidifiquen métricas malas porque no hay notificaciones de tiempo real:  
  * Información dispersa en múltiples herramientas y fuentes.  
  * Dependencia de las capacidades individuales de cada DCS.  
  * Interpretación subjetiva de los datos, con criterios y conclusiones muy dispares entre perfiles.  
  * Falta de visibilidad sistemática a nivel hotel.  
  * Dificultad para priorizar cuentas, hoteles o señales de alto impacto.  
* **Gobierno de Datos (Ausencia de Estandarización)**: Dependencia de una capa semántica inexistente. Los analistas (Shadow IT) desarrollan sus propios *Data Studios* lo que lleva a resultados incongruentes en métricas tan vitales como la producción y cancelación de cuentas, rompiendo la confianza de la métrica.  
* **Escalabilidad**: Al gestionar el canal directo para cientos de cadenas y más de 2000 propiedades, el análisis manual es imposible de escalar en profundidad sin dejar de dar soporte óptimo a hoteles secundarios.  
  * Análisis poco estandarizado y difícil de escalar.  
  * Alto esfuerzo manual para analizar y cruzar datos.  
* **Gestión de Incidencias:** Falta de trazabilidad (Lineage) y alertas proactivas; el equipo de datos se entera de los errores cuando negocio reclama el dato:  
  * Detección reactiva de problemas (cuando el impacto ya se ha producido).

## 

## 2.3. Casos de uso prioritarios {#2.3.-casos-de-uso-prioritarios}

Esta sección define los casos de uso que se han seleccionado durante la fase de Discovery a fin de enfocar el diseño hacia quién usará la solución y las tareas concretas, priorizando aquellos que aportarán valor inmediato a negocio.

| ID | Caso de uso | Descripción breve  | Consumidor | Prioridad |
| ----- | ----- | ----- | ----- | ----- |
| *UC-01* | *Sistema de Alertas Tempranas* | *Recepción de notificaciones proactivas (ej. vía Slack) en caso de caídas anómalas de ventas, con enlaces para completar la información.* | *DCS,* Direct Channel Specialist *(Account Managers)* | *Alta* |
| *UC-02* | *Dashboard Integral Actualizado* | *Panel unificado para presentar el análisis de un cliente integrando alertas históricas y un resumen automático de IA sobre tráfico, ventas, año anterior y presupuestos.* | *DCS,* Direct Channel Specialist *(Account Managers)* | *Alta* |
| *UC-03* | *Analítica Conversacional* | *Uso de un agente conversacional para que el equipo de marketing recupere agrupaciones de datos limpios y tendencias rápidamente (ej. top de extras más vendidos).* | *Data / Marketing* | *Media* |

Algunos de los escenarios relevantes por cada caso de uso podrían ser:

1) *UC-01 \- Alertas y dashboard*  
   1) Escenario: El DCS se conecta a Slack y recibe una alerta informando de que uno de los hoteles que gestiona ha sufrido una caída en ventas muy significativa. Normalmente presenta entre 8-10 reservas al día y ayer únicamente tuvo 2 reservas.   
      La alerta debería incluir: hotel afectado, breve descripción del *issue* y un enlace a un dashboard donde el DCS puede completar la información y tener más contexto.   
    


2) *UC-02 \- Dashboard Integral de Reunión*  
   1) Escenario: El DCS tiene una reunión con un cliente y necesita ir preparado con la información de la cuenta actual y su evolución de los últimos meses.    
      El DCS debería poder acceder a un dashboard donde consultar todos los avisos que ha recibido la cuenta en los últimos meses. Además, podría pedir un análisis global a la IA sobre cómo están yendo las ventas de ese cliente en concreto:  
* Ejemplo de pregunta: *quiero el análisis global de ventas y tráfico de la cuenta Mallorca Paraíso comparado con el año pasado y objetivos de este año)*. 

        (c) *UC-03 \- Analítica Conversacional*  
   (i) 	Escenario: Se quiere lanzar una comunicación a clientes sobre la funcionalidad de reserva de extras (ejemplo: cuáles son los extras que más se reservan). El usuario le solicita a un *agente conversacional* que tiene acceso a los datos, que haga un análisis de los extras reservados durante los últimos 12 meses, los categorice dependiendo del producto que se oferta y que informe del TOP 10 de extras más reservados.

Para averiguar si un KPI está funcionando correctamente, *Roiback* suele hacer análisis de tendencias (según el contexto del cliente), teniendo en cuenta estacionalidad, tipología del hotel (urbano / vacacional) y estrategia comercial, y distintas comparativas:

* Comparativa histórica, principalmente frente al mismo periodo del año anterior.  
* Comparativa frente a objetivos (budget), cuando existen objetivos definidos.  
* Comparación con hoteles similares, realizada de forma manual, para entender el rendimiento relativo.

Los KPIs que suelen indicar primero que hay un problema son:

* Nº Reservas / Producción (€) por fecha de reserva.  
* Nº Reservas / Producción (€) por fecha de estancia a futuro (On the books).  
* Tráfico web  
* Conversión

Roiback realiza un análisis de diagnóstico para analizar las cuentas y asegurarse de que todo va bien:

1. Análisis de ventas a nivel cadena – Booking Window (BW)  
2. Análisis de ventas confirmadas a futuro – Travel Window (TW)  
3. Análisis de cancelaciones   
4. Análisis de tráfico y conversión a nivel cadena  
5. Análisis en profundidad por dimensiones combinables  
6. Análisis de la demanda  
7. Análisis de competitividad y paridad de precios  
8. Análisis del programa de fidelización  
9. Análisis de campañas de marketing  
10. Análisis del producto ofertado en la web oficial  
11. Comparativa con hoteles o cadenas similares

En el caso de este proyecto, se dará prioridad a los primeros tres análisis: booking window, travel window y cancelaciones, con el objetivo de incrementar la calidad de los resultados en este periodo de tiempo restante.

**Análisis de ventas a nivel cadena – Booking Window (BW)**

* Períodos de fecha de reserva a tener en cuenta para el análisis: última semana y últimas 4 semanas  
* Se tienen en cuenta las reservas confirmadas, modificadas, canceladas y no shows.  
* Sería interesante considerar campos como segmento de cliente y origen de la reserva.  
* El análisis también se hace a nivel de cadena (y/u hotel).  
* Se tienen en cuenta los distintos KPIs prioritarios: TTV, RN, Bookings, ADR, LoS, ABV (para más información ver el glosario de datos)

**Análisis de ventas confirmadas a futuro – Travel Window (TW)**

* Períodos de fecha de check Out a tener en cuenta para el análisis: acumulado hasta ese momento del año, y final del año pasado.  
* Se tienen en cuenta las reservas confirmadas, modificadas (y no shows????).  
* Sería interesante considerar campos como segmento de cliente y origen de la reserva.  
* El análisis también se hace a nivel de cadena (y/u hotel).  
* Se tienen en cuenta los distintos KPIs prioritarios: TTV, RN, Bookings, ADR, LoS, ABV (para más información ver el glosario de datos)

**Análisis de cancelaciones** 

* Períodos de fecha de check Out a tener en cuenta para el análisis: año anterior y últimas 4 semanas.  
* Se tienen en cuenta las reservas canceladas y el motivo de cancelación.  
* Sería interesante considerar campos como segmento de cliente y origen de la reserva.  
* El análisis también se hace a nivel de cadena (y/u hotel).  
* Se tienen en cuenta los distintos KPIs: total de cancelaciones, Lead Time y cancellation rate.

## 

## 2.4. Requisitos funcionales {#2.4.-requisitos-funcionales}

En esta sección se detallan los **requisitos funcionales** que resolverá este diseño. Estos requisitos representan el *“qué”* del proyecto, definiendo el comportamiento y las capacidades que la plataforma debe ofrecer a los usuarios finales y a la organización.

* **Diccionario de Datos Estandarizado:** Generación de un marco común para asegurar que todos utilizan fórmulas idénticas al analizar el negocio (por ejemplo, definir claramente cómo se debe calcular el *porcentaje de cancelació*n): definición clara de KPIs.  
* **Centralización del Diagnóstico:** Capacidad para unificar métricas provenientes de la ventana de reservas (Booking Window), la ventana de estancias futuras (Travel Window), tráfico web, conversión, disponibilidad, paridad de precios y cancelaciones en un único entorno de análisis.  
* **Comparativas Dinámicas Consolidadas:** Posibilidad de visualizar métricas como TTV o Room Nights comparando tramos dinámicos de tiempo de forma simultánea (ej. últimos 7 días vs últimas 4 semanas vs mismo periodo exacto del año anterior).  
* **Modelado de Agrupaciones (Clustering):** Capacidad del sistema para generar automáticamente clusters o segmentos de propiedades *similares* que faciliten la comparativa de mercado basándose en estacionalidad, destino u otros criterios algorítmicos.  
* **Sistema de alertas automáticas** (integrado con Slack como punto de entrada principal para alertas y consultas) sobre desviaciones críticas, incluyendo dashboards de soporte de alertas accesibles y contextualizando los avisos, además de análisis bajo demanda en lenguaje natural. La desviación dependerá de cada cuenta (cadena/hotel), por eso será importante entender el comportamiento y tendencia de cada una para evaluar cuándo una desviación es crítica o no.

Los usuarios finales de esta solución serán el equipo DCS (Direct Channel Specialist, Account Managers) y el equipo de analistas de datos (BI).

## 2.5. Requisitos técnicos (no funcionales) {#2.5.-requisitos-técnicos-(no-funcionales)}

En esta sección se detallan los **requisitos técnicos (no funcionales)** que resolverán este diseño. Estos requisitos representan el “cómo” del proyecto, definiendo el marco tecnológico, la arquitectura y los estándares de ingeniería necesarios para soportar las funcionalidades de negocio. Se centran en la infraestructura y la calidad del software, definiendo cómo se deben construir, asegurar y optimizar las soluciones en el entorno de la nube (GCP) para garantizar el rendimiento, escalabilidad y mantenimiento a futuro.

* **Motor de Anomalías Machine Learning:** Despliegue de un algoritmo predictivo ajustado a las particularidades, vacaciones de origen/destino y picos naturales de cada hotel individual, ya que las caídas porcentuales no impactan igual a cadenas diferentes.  
* **Plataforma de Gobernanza:** Empleo de una herramienta técnica de metadatos y glosarios (como Google Dataplex) para mantener centralizado el diccionario semántico para los departamentos.  
* **Infraestructura DWH Moderna:** Estructuración y modelado dentro de Google BigQuery garantizando los entornos unificados requeridos.  
* **Automatización** y orquestación de procesos.  
* **Gestión de Identidades (IAM):** Implementación estricta del principio de mínimo privilegio (Least Privilege) y control de acceso basado en roles (RBAC) a nivel de servicio y de dataset.  
* **Seguridad de Red:** Los servicios de datos no deben tener IPs públicas expuestas; la comunicación debe realizarse dentro de una VPC privada o mediante túneles seguros.  
* **Ingeniería y DevOps (Mantenibilidad):**  
  * Infraestructura como Código (IaC): Todo el aprovisionamiento de recursos en GCP debe realizarse mediante código, evitando configuraciones manuales en consola.  
  * CI/CD: Los pipelines de datos deben desplegarse mediante procesos de integración y despliegue continuo automatizados.  
  * Versionado: Todo el código (SQL, Python, Terraform) debe estar versionado en repositorios Git siguiendo una estrategia de ramas definida.  
* **Operabilidad y Costes:**  
  * Observabilidad: Centralización de logs y métricas para permitir la trazabilidad de errores y la configuración de alertas automáticas ante fallos de pipelines.

## 

## 2.6. Exclusiones, supuestos y limitaciones {#2.6.-exclusiones,-supuestos-y-limitaciones}

En esta sección se detallan aquellos aspectos que delimitan el alcance del proyecto de forma explícita así como aquellas asunciones se han hecho y las restricciones técnicas existentes.

### 2.6.1. Exclusiones {#2.6.1.-exclusiones}

* El desarrollo no incluye datos PII por ahora.  
* No se requiere una política de archivado en Cold Storage por el momento.  
* No se aplicarán por el momento reglas de calidad más allá de las básicas.  
* No se diseñará la capa raw ni métodos de ingesta puesto que se consumirá los datos directamente del Data Warehouse de Roiback.

### 2.6.2. Supuestos {#2.6.2.-supuestos}

* Se asume que los datos en la capa raw de Roiback son de calidad suficiente para los casos de uso definidos.  
* Se asume que el cliente proporcionará acceso a las fuentes de datos necesarias.  
* Se asume que los formatos de los datos de origen no cambiarán sin previo aviso.

###  2.6.3. Limitaciones técnicas {#2.6.3.-limitaciones-técnicas}

* Los datos se encuentran en multiregión, pero el modelo de ML tendrá mejor evolución en *europe-west1.* Así qué habrá que tener en cuenta un movimiento de regiones cruzadas.

# **3\. Diseño de arquitectura a alto nivel** {#3.-diseño-de-arquitectura-a-alto-nivel}

Este apartado define la **visión estructural** de la solución diseñada describiendo los principios arquitectónicos, el diagrama general de bloques y la justificación de las decisiones arquitectónicas clave proporcionando una **foto a alto nivel** del sistema.

## 3.1. Principios de arquitectura {#3.1.-principios-de-arquitectura}

La solución se diseña siguiendo los siguientes principios fundamentales que garantizan su sostenibilidad, seguridad y escalabilidad a largo plazo.

### 3.1.1. Escalabilidad {#3.1.1.-escalabilidad}

El objetivo de esta solución es garantizar que el sistema soporte crecimiento en volumen de datos y concurrencia sin degradación del servicio.

* **Separación Cómputo/Almacenamiento:** Uso de BigQuery, que escala ambas dimensiones de forma independiente.  
* **Servicios Serverless:** *S*e prioriza el uso de servicios serverless como Cloud Functions o Cloud Run para el procesamiento de datos, que escalan automáticamente según la demanda.

### 3.1.2. Diseño de seguridad {#3.1.2.-diseño-de-seguridad}

El objetivo de esta solución es proteger la integridad y confidencialidad mediante un enfoque “Zero Trust”.

* **Mínimo Privilegio (PoLP):** Permisos granulares limitados estrictamente a los recursos necesarios.  
* **Encriptación:** Datos cifrados en reposo y en tránsito (TLS 1.2+).

### 3.1.3. Automatización {#3.1.3.-automatización}

El objetivo de esta solución es minimizar la intervención manual para reducir errores y acelerar el *Time-to-Market*.

* **IaC:** Infraestructura como Código con Terraform para replicar entornos (desarrollo y producción).  
* **CI/CD:** Despliegue automático de pipelines con Gitlab CI/CD.  
* **Orquestación**: Uso de Dataform Workflows para programar los flujos de datos.

### 3.1.4. Observabilidad {#3.1.4.-observabilidad}

El objetivo de esta solución es tener visibilidad total sobre la salud de los procesos y la calidad del dato.

* **Logging Centralizado:** Envío de logs estructurados a Google Cloud Logging.  
* **Alertas:** Notificaciones multicanal (Email/Slack) ante fallos de SLA o anomalías.  
* **Monitorización**: Uso de Google Cloud Monitoring para visualizar métricas y crear dashboards.

## 3.2. Diagrama de arquitectura {#3.2.-diagrama-de-arquitectura}

*![][image1]*

La arquitectura presentada ilustra un ecosistema de datos moderno, escalable y gobernado, construido sobre Google Cloud Platform (GCP). El diseño sigue un flujo lógico de izquierda a derecha, estructurando el ciclo de vida del dato desde su captura hasta su explotación analítica.

* ***Ingesta y landing:***  El flujo comienza con la información ya almacenada en BigQuery, que actúa como el motor central de almacenamiento y procesamiento.  
  * Fuentes Heterogéneas: Se integran datos de tráfico (Google Analytics 4), datos transaccionales del motor de reservas (Booking Engine), y datos de CRM en el Data Warehouse de los proyectos *roiback-analytics* y *roiback-web-demand*.  
  * Aterrizaje (Raw): Los datos ya se habían depositado inicialmente en una zona de Landing/Bronze. Esa zona es interna de Roiback, que ya utilizan en otros casos de uso. Sin embargo, será el punto de partida de Devoteam para todos los procesos que se implementarán en este proyecto.  
* **Procesamiento y Transformación:** Se extrae la información de los distintos Data Warehouses y posteriormente los datos pasan por un proceso de refinamiento por capas para transformar los datos técnicos en conocimiento de negocio:  
  * Capa Silver (estandarizada): Se aplican reglas de limpieza y normalización. Es aquí donde se resuelven las discrepancias de formato y se preparan los datos para ser cruzados.  
  * Capa Gold (capa de negocio): Se realiza el modelado final (esquema en estrella). En esta etapa se consolidan las métricas tanto de tráfico web con las ventas reales (permitiendo el análisis de conversión y *booking interest)* como las métricas de reservas solicitadas en el proceso diagnóstico.  
  * *Capa Platinum:* capa que contiene datos altamente refinados, agregaciones complejas y, lo más importante, los outputs de los modelos de IA.

* ***Gobernanza y Calidad con Knowledge Catalog:*** De forma transversal a las capas de almacenamiento, Knowledge Catalog actúa como la capa de control y gestión:  
  * Catalog & Search: Centraliza los metadatos de las tablas (Bronze, Silver, Gold), permitiendo que los analistas, técnicos y negocio encuentren rápidamente la información.  
  * Data Quality: Automatiza la validación de los datos (nulos, duplicados, formatos) y rastrea el linaje desde la ingesta hasta el reporte final, garantizando la confianza en los KPIs.  
  * Business Glossary (Glosario de Negocio): Provee un diccionario centralizado de términos estandarizados. Vincula definiciones de negocio críticas (como *Booking Interest, TTV o Tasa de Conversión*) con las columnas técnicas en BigQuery. Esto asegura que cuando un usuario consulta un informe, la definición del KPI sea única y consensuada para todo el área de negocio.


* ***ML y Consumo:***   
  * Business Intelligence: Looker Studio se conecta directamente a la Capa Gold o Platinum de BigQuery. Esta conexión asegura que los dashboards de análisis de diagnósticos consuman datos ya procesados y optimizados.  
  * IA y Machine Learning:   
    * Detección de anomalías: Monitorización inteligente que alerta sobre caídas inusuales en el flujo de reservas o en la disponibilidad de los hoteles.  
    * Generative AI: Implementación de asistentes virtuales y automatización de contenido personalizado para mejorar la experiencia del cliente y la captación en el programa de fidelización.  
    * Clustering: Segmentación avanzada de hoteles y clientes. Esto permite cumplir con el objetivo de *comparar hoteles similares* basándose en comportamiento real y no solo en categorías estáticas.

## 3.3. Descripción de componentes {#3.3.-descripción-de-componentes}

Tras visualizar la arquitectura en el diagrama anterior, esta sección detalla los componentes lógicos y físicos que conforman la solución. Aquí se define la estrategia de ingesta, el paradigma de procesamiento y el patrón de almacenamiento que soportará los requisitos del negocio.

### 3.3.1. Capa de ingesta y orígenes {#3.3.1.-capa-de-ingesta-y-orígenes}

Esta capa actúa como el punto de entrada a la plataforma de datos. 

**Componentes principales**

* **BigQuery**: La capa raw de Roiback ya se encuentra en BigQuery, por lo que no se requiere un proceso de ingesta tradicional desde fuentes externas para el alcance inicial de este proyecto. Para más información sobre los orígenes, revisar el siguiente [inventario de fuentes de datos.](https://docs.google.com/spreadsheets/d/10rxy6XMkEL3yry4BKmOVlNXaTWiDUdT6N1adUhJtsFY/edit?usp=sharing) No se ha podido analizar volumetría debido a falta de permisos en BigQuery sobre los metadatos de las tablas originales. Sin embargo, se obtiene tabla de volumetría ofrecida por Roiback al  inicio del proyecto:

| Datos | Observaciones |
| :---- | :---- |
| Reservas consolidadas | 9M de registros. Aproximadamente 110 columnas. Algunas de ellas de tipo record. Datos desde 2018\. Modelo One Big Table. |
| Tráfico Web | 1400 Webs. Volumen aproximado de 7TB (lógicos). 5000M de registros. Ingesta diaria de entre 10M y 30M de registros. Datos consolidados entre dos tablas: Motor reservas Resto Web 20 columnas por tabla. |
| Cuentas vía excel | Datos consolidados en BigQuery. Volumen irrelevante. |
| Comparativa vs budget a nivel de cadena | Datos consolidados en BigQuery. Volumen irrelevante. |

# 

### 3.3.2. Capa de procesamiento y lógica de negocio {#3.3.2.-capa-de-procesamiento-y-lógica-de-negocio}

Esta capa actúa como el motor computacional de la arquitectura. En ella residen los algoritmos y reglas que transforman los datos crudos en activos de información aplicando limpieza, estandarización, enriquecimiento y agregación.

**Estrategia de Procesamiento Seleccionada**

* **Procesamiento por lotes (batch).** Se utilizará un enfoque Batch para las transformaciones de datos y el reentrenamiento de modelos de ML. Las actualizaciones de datos son diarias, con algunas fuentes actualizándose con mayor frecuencia (cada hora), como el caso de la capa de consumo para que los dashboards estén lo más actualizados posibles, y los procesos de alertas dos veces al día.  
* ***Arquitectura híbrida***  
  *Para el caso de uso de dashboards, se podrán tener datos actualizados durante el día, mientras que para las alarmas se ejecutarán los procesos con menor frecuencia (una o dos veces al día).*

### 3.3.3. Capa de persistencia y almacenamiento {#3.3.3.-capa-de-persistencia-y-almacenamiento}

Esta capa es donde se define cómo y dónde se guardan los datos a lo largo de su ciclo de vida. La arquitectura de almacenamiento debe equilibrar el coste, el rendimiento de lectura y la capacidad de recuperación ante desastres.

**Patrón de Arquitectura de Datos**

La solución implementa el patrón de arquitectura Medallion (Bronze, Silver, Gold). Este enfoque organiza los datos en zonas de calidad creciente, garantizando que el dato fluya desde su estado crudo (Bronze) hasta un estado refinado y validado (Silver), finalizando en modelos optimizados para el consumo (Gold). Esto asegura trazabilidad completa y permite regenerar el sistema desde la fuente en caso de error. En el caso de Roiback, el equipo ofrecerá la capa raw.

**Gobierno**  
Para garantizar la eficiencia de costes y el cumplimiento normativo:

* ***Metadatos:*** Se utilizará un Catálogo de Datos centralizado para registrar definiciones, propietarios del dato (Data Owners) y linaje.

### 3.3.4. Capa de consumo {#3.3.4.-capa-de-consumo}

Esta capa representa la interfaz entre la plataforma técnica de datos y los usuarios de negocio o aplicaciones externas. Su objetivo es democratizar el acceso a la información, garantizando que los datos procesados en las capas anteriores estén disponibles de forma segura, gobernada y en el formato adecuado para cada tipo de consumidor (humano o máquina).

**Modalidades de Consumo**

* ***1\. Business Intelligence (BI) y Reporting:***  
  *Orientado a la visualización de datos, seguimiento de KPIs y toma de decisiones estratégicas.*  
  * ***Herramienta:** Data Studio.*  
  * ***Estrategia:** Se prioriza el uso de modelos de datos certificados (Capa Gold) para asegurar que todos los departamentos reporten las mismas cifras ("Single Source of Truth").*   
* **2\. Analítica Avanzada y Data Science:**  
  Entornos dedicados a la exploración profunda, minería de datos y desarrollo de modelos de Machine Learning.  
  * **Herramienta:** BigQuery ML  
  * **Acceso:** Conexión directa a la capa Platinum (para datos granulares), con capacidad de cómputo aislada para no afectar el rendimiento de los reportes corporativos. Se utilizará BigQuery ML para la detección de anomalías y clustering de datos.  
* ***3\. Alertas y Notificaciones:***  
  *Mecanismos para notificar la posible presencia de anomalías de forma inmediata.*  
  * ***Mecanismo:*** Slack para el envío de alertas de anomalías y forecasting.   
* ***4\. Asistente Conversacional***  
  * ***Herramienta:*** BigQuery Conversational Analytics Agent  
  * ***Uso:*** Se desarrollará un asistente de IA para consultas en lenguaje natural, con respuestas concisas y la posibilidad de verificar las fuentes.

## 3.4. Decisiones de diseño {#3.4.-decisiones-de-diseño}

En este apartado se documentan las decisiones arquitectónicas y tecnológicas adoptadas para la solución así como su justificación. El objetivo de esta sección no es realizar un listado exhaustivo de todas las herramientas elegidas, sino registrar aquellas elecciones críticas donde existían varias alternativas viables. En este sentido, se explica el porqué de la selección final basada en criterios objetivos (coste, rendimiento, time-to-market, skills del equipo o restricciones de seguridad), dejando constancia de las alternativas descartadas para evitar re-evaluaciones futuras redundantes.

| Decisión | Opción elegida | Alternativa Descartada | Justificación |
| :---- | :---- | :---- | :---- |
| Orquestación Capa Gold | Dataform Workflow | Cloud Workflows | No se va a automatizar el proceso ETL por el momento. Se establecerá un cron específico para los distintos casos de uso de este proyecto. |
| *Agente IA* | *BigQuery Conversational Agent* | *SDK Agent* | *\#Justificación\#* |
| Orquestación Alertas | Cloud Workflows | Cloud Composer | Se opta por una solución serverless y de menor coste para la orquestación de los pipelines de Dataform, ya que la complejidad actual no justifica el uso de Composer. |
| Transformación | Dataform | dbt | Dataform se integra de forma nativa con BigQuery y ofrece funcionalidades de linaje de datos y control de versiones sin coste adicional. |
| Machine Learning | *BigQuery ML* | *Vertex AI, Scikit-learn* | BigQuery ML permite entrenar y desplegar modelos de ML directamente en BigQuery con SQL, lo que simplifica el desarrollo y reduce la necesidad de mover datos. Es adecuado para los casos de uso de forecasting, detección de anomalías y clustering. |
| Gestión de código fuente | GitLab | GitHub, Bitbucket, etc. | Es la herramienta que utiliza actualmente el cliente. |
| Infraestructura como código | Terraform | Pulumi, CloudFormation | Es la herramienta preferida por el cliente y recomendada por DVT como IaC. |
| Orquestador de IaC | Atlantis | Despliegue manual | Se propone Atlantis para facilitar y automatizar los despliegues de infraestructura. |

# 

# **4\. Diseño técnico detallado y flujos de datos** {#4.-diseño-técnico-detallado-y-flujos-de-datos}

Esta sección desciende al nivel de implementación (bajo nivel) detallando la configuración del stack, la lógica de los pipelines, las especificaciones por capa de la arquitectura de datos y las estrategias de optimización física.

El stack tecnológico detallado a continuación puede estar sujeto a ajustes menores durante la implementación basados en hallazgos técnicos o cambios en requisitos. Cualquier cambio significativo será comunicado y documentado.

## 4.1. Stack tecnológico {#4.1.-stack-tecnológico}

A continuación se detallan los componentes que conformarán la solución:

* **Capa de ingesta**  
  * ***Tecnología:*** BigQuery  
  * ***Justificación:*** La capa raw de Roiback ya reside en BigQuery.

* **Capa de almacenamiento**  
  * ***Tecnología**:* BigQuery  
  * ***Justificación**:* Data warehouse serverless, escalable y con integración nativa con el resto de herramientas de GCP.  
* **Capa de transformación:**  
  * ***Tecnología**:* Dataform  
  * ***Justificación**:* Transformaciones SQL, control de versiones, testing y linaje de datos integrado en BigQuery.

* **Capa de explotación:**  
  * ***Tecnología**:* Data Studio, Slack, Asistente Conversacional (IA)  
  * ***Justificación**:* Herramientas de BI y comunicación ya utilizadas por el cliente, y una nueva interfaz de IA para facilitar el acceso a los datos.  
* **Orquestación:**  
  * ***Tecnología:*** Dataform Workflows  
  * ***Justificación**:* Inicialmente se utilizará Dataform Workflows para ejecutar los distintos procesos. En caso de existir dependencias entre otros procesos, se utilizará Cloud Workflows como orquestador serverless, económico y suficiente para gestionar las dependencias de los pipelines de Dataform.  
* **MLOps**:  
  * ***Tecnología:*** BigQuery ML  
  * ***Justificación:*** Simplifica el ciclo de vida de los modelos de ML al estar integrados en BigQuery.

## 4.2. Diseño de data pipelines {#4.2.-diseño-de-data-pipelines}

En esta sección se detalla la metodología técnica para la ingesta, movimiento y transformación de los datos así como el flujo de la información entre las distintas zonas de la arquitectura, garantizando los requisitos de latencia, integridad y disponibilidad.

### 4.2.1. Estrategia de carga de datos {#4.2.1.-estrategia-de-carga-de-datos}

En esta sección se define la estrategia de movimiento y carga de datos desde los sistemas origen.

* **Tipo de carga:** Incremental para tablas de hechos (basado en modification\_timestamp para tabla de bookings y fecha\_modificacion para tablas de GA4) y Full Refresh para tablas maestras.

* **Frecuencia de Ejecución:**  
  * La Tabla de Bookings se actualiza cada hora, por tanto, la capa Gold se ejecutará de acuerdo a esta ejecución para mantener el Dashboard actualizado con la última información..  
  * La capa Platinum con la información de los modelos de anomalías y clustering se lanzará inicialmente una vez al día, con posibilidad de dos ejecuciones. Todas las tablas a las 8.30am ya están actualizadas. El cron para los procesos de anomalías y clustering se pueden establecer sobre 9am.  
* **Criterio de Reprocesamiento:** Capacidad de ejecutar cargas *Full* bajo demanda mediante ejecución del workflow para regenerar históricos, en caso de que sea necesario.

### 4.2.2. Estrategia de transformación de datos {#4.2.2.-estrategia-de-transformación-de-datos}

En esta sección se define la estrategia de transformación de datos detallando el enfoque arquitectónico y las herramientas que procesarán el dato para aplicar la lógica de negocio y estructura.

En este diseño se ha optado por un enfoque TL dadas las siguientes circunstancias:

* Los datos ya están cargados en BigQuery (capa raw de Roiback).  
* Se *aprovechará la potencia de cómputo de BigQuery para realizar las transformaciones con Dataform.*

Por tanto, para realizar dichas transformaciones se ha elegido como **herramienta principal** Dataform, que permite definir los pipelines de SQL con control de versiones, tests y además tiene integración nativa con BigQuery.

La lógica de transformación por capas se explicará con más detalle en la [sección 4.3](#4.3.-arquitectura-de-datos) del presente documento. 

Una posible estructura de Dataform podría ser la siguiente:

![][image2]

Explicación estructura Dataform:

* sources/ (Capa de Origen)  
  * Es el punto de entrada donde se declaran los datos para que se puedan usar como fuente en Dataform.  
  * Contenido: Archivos .sqlx con el tipo declaration.  
  * Organización: Carpetas por sistema origen (crs, core, google\_analytics, etc.). Esto permite saber rápidamente de dónde viene la información.  
* intermediate/ (Capa de Intermedia)  
  * Es una capa intermedia que se utilizará opcionalmente en caso necesario para transformaciones intermedias.

* output/ (Capa de Salidas).

  * Se organizará de la siguiente forma:

    * silver/ (Datos Estandarizados)

      * Objetivo: Limpieza inicial, renombrado de columnas, cambio de tipos de datos (castings) y filtros básicos.

    * gold/ (Modelos de Negocio)

      * Objetivo: Organizado por casos de uso (ej: account analysis). Se crean tablas dimensionales o de hechos (Star Schema).

    * platinum/ (Casos de Uso Específicos)

      * Capa de alta especialización.

      * Objetivo: Modelos finales para reportes muy específicos, Data Science o integraciones de salida. Es el nivel más refinado y listo para el usuario final.

### 4.2.3. Estrategia de calidad del dato {#4.2.3.-estrategia-de-calidad-del-dato}

En esta sección se detalla el enfoque adoptado para la validación escalonada de datos que impide la propagación de datos erróneos hacia las capas de consumo.

* **Framework**: Assertions de Dataform y/o Data Quality jobs de Knowledge Catalog.

* **Controles implementados:**  
* Se implementarán reglas de calidad básicas como la detección de nulos, duplicados e integridad referencial.  
* Las reglas específicas se definirán durante la fase de implementación ya que no es algo prioritario.

* **Manejo de errores:** Si una regla de calidad falla, se podrá optar por detener el pipeline, enviar una alerta o mover los registros a una tabla de cuarentena. La acción a tomar se decidirá en función de la criticidad de la regla.

* ***Notificaciones:*** Las alertas de calidad se enviarán a un canal de Slack o a correos corporativos.

### 4.2.4. Estrategia de orquestación de datos {#4.2.4.-estrategia-de-orquestación-de-datos}

La orquestación es el componente central que coordina, planifica y monitorea la ejecución de los flujos de datos (pipelines). Esta sección define cómo se gobierna el ciclo de vida de los procesos, asegurando que las tareas se ejecuten en el orden correcto, en el momento adecuado y con los recursos necesarios. El objetivo es pasar de una ejecución de scripts aislados a un sistema resiliente, observable y automatizado que garantice la entrega del dato.

Para la gestión centralizada, programación y monitorización de estos flujos de trabajo, se utilizará dos tipos de orquestación: Dataform Workflow y Cloud Workflows. Estas elecciones permiten:

Cloud Workflows:

* Definición como Código (DaC): Todos los flujos se definen mediante código YAML, lo que permite control de versiones (Git), revisión de código y despliegue automatizado (CI/CD).  
* Los procesos se estructuran como DAGs, lo que permite visualizar claramente las tareas y sus relaciones.  
* Se utilizará Cloud Workflows para los procesos de lectura  de nuevas anomalías desde BigQuery.


Dataform Workflow:

* Sistema de cron propio de Dataform que permite ejecutar procesos mediante un job.   
* Inicialmente no se va automatizar el proceso completo de ETL, sino que se configurará para alinear las ejecuciones y que el los casos de uso de este proyecto se ejecuten acorde los datos que se utilizan de otros Data Warehouses diferentes.

**Organización de flujos (DAGs/Workflows)**  
Para garantizar la mantenibilidad, los procesos de datos se deben estructurar en unidades lógicas de trabajo. Esta segmentación facilita la detección de errores, permite re-ejecuciones parciales y clarifica la propiedad de cada proceso.

* **Estrategia de agrupación**: Los flujos se organizará por *\#Ejemplo: Dominio de Negocio (Ventas/Logística) / Frecuencia de carga / Capa de datos\#*.  
* **Nomenclatura**: Se seguirá el estándar de nombres: *\#Ejemplo: \[frecuencia\]\_\[dominio\]\_\[acción\]. EJ: daily\_sales\_ingestion, hourly\_inventory\_update\#*.

**Gestión de dependencias**  
La integridad de los datos depende estrictamente del orden de ejecución. Se establece un modelo de dependencias *upstream* (aguas arriba) y *downstream* (aguas abajo) para asegurar que ningún proceso comience sin que sus prerrequisitos (datos disponibles, calidad validada, procesos previos,...) se hayan completado exitosamente.

Las **reglas de dependencia** que se seguirán, son las siguientes:

* **Intra-Pipeline**: Para el caso de Dataform Workflow, las dependencias entre tablas dentro de un mismo pipeline se gestionarán automáticamente con la función ref() de Dataform. En el caso de Cloud Workflows, se respetará el orden de las tareas.   
* **Inter-Pipeline**: Se utilizarán triggers de Cloud Workflows para encadenar la ejecución de diferentes pipelines.  
* **Bloqueo por Calidad**: La promoción de datos entre capas (ej. Silver a Gold) se detendrá automáticamente si las reglas de calidad *definidas en la [sección 4.2.3](#4.2.3.-estrategia-de-calidad-del-dato)* no son satisfactorias.

Se definirán los siguientes **triggers** para los procesos de orquestación:

* ***Basado en Tiempo (Schedule):** \*\[Ej.*   
  * *Cron expression: 0 \*/2 \* \* \** para la capa de modelado y para los análisis de diagnóstico.  
  * *Cron expression: 0 9 \* \* \** para los modelos de machine learning (anomalías y clustering).

**Resiliencia y gestión de errores (reintentos y alertas)**

En sistemas distribuidos, los fallos transitorios (cortes de red, timeouts de APIS,...) son inevitables. Para minimizar la fatiga de alertas y la intervención manual, se define una política de auto-recuperación y escalado de notificaciones. 

La **configuración de resiliencia** propuesta incluye:

* ***Errores Fatales:*** Los fallos de código o validación de esquema no tendrán reintentos (Fail Fast) y se notificarán inmediatamente.  
* ***Canales de Alerta:***  
  * *Warning:* Canal de Slack. Aún no se ha definido el canal de Slack que se usará.

## 4.3. Arquitectura de Datos {#4.3.-arquitectura-de-datos}

Esta sección define la organización lógica de los datos para la cual se ha adoptado una arquitectura multicapa que sigue el patrón de arquitectura medallón para garantizar que los datos se refinan progresivamente a medida que fluyen a través del sistema.

Este enfoque permite desacoplar la extracción de la transformación, asegurando la trazabilidad (linaje), facilitando la auditoría y optimizando tanto el costes de almacenamiento como el rendimiento de las consultas de negocio.

![][image3]

###  4.3.1 Capa Bronze  {#4.3.1-capa-bronze}

La **capa bronce**, también conocida como **capa raw** o **landing**, en este proyecto se corresponde con los datos ya almacenados en dos de los proyectos de Roiback

**Especificaciones de implementación**

* **Tablas relevantes:** bookings, GA4 (tb\_data\_engine\_yes / tb\_data\_engine\_no), accounts, properties, tb\_map\_country\_iso, tb\_map\_host\_traffic.  
* **Estrategia y frecuencia de carga:** La tabla con mayor frecuencia de carga es la tabla de Bookings, que se ejecuta cada hora. El resto de tablas se ejecutan una vez al día. Normalmente a las 8.30AM ya se han actualizado todas.  
* **Estrategia de clustering:** Todas las tablas a utilizar en este proyecto, salvo las tablas maestras, utilizan chain\_id como campo como estrategia de clustering.

* **Estrategia de particionamiento:** Se utiliza el campo fecha de modificación como campo de partición. Este campo existe tanto en la tabla de bookings como en la tablas provenientes de GA4.

* **Política de retención:** Actualmente el equipo de Roiback no tiene ninguna política de retención activada.

### 4.3.2 Capa Silver {#4.3.2-capa-silver}

La **capa silver** es aquella en la que los datos crudos se convierten en información fiable aplicando procesos de limpieza, estandarización, tipado y deduplicación. Aunque los datos ya son técnicamente correctos, mantienen una estructura similar a la de origen (3NF o normalizada) y aún no están totalmente modelados para el consumo de negocio. 

Los **principios rectores** de esta capa son los siguientes:

* **Calidad técnica**: Se eliminan duplicados y valores corruptos.  
* **Estandarización**: Nomenclaturas unificadas (ej. snake\_case) y formatos de fecha consistentes (ISO-8601).  
* **Historización**: Gestión de la dimensión tiempo y cambios en los datos.

**Especificaciones de transformación**

* **Limpieza y normalización**  
  * **Gestión de valores nulos:** Reemplazar NULLs en dimensiones por 'N/A' *.*  
  * **Formatos:** Casteo de strings a tipos numéricos/fecha correctos en caso necesario.*.*

* **Estrategia de deduplicación:** Uso de ROW\_NUMBER() OVER (PARTITION BY id ORDER BY modification date DESC) para obtener el estado actual.

* **Gestión de Historia (SCD):** No se aplicará SCD Tipo 2 en esta fase del proyecto.

* **Cálculo de deltas**: Se identificarán registros nuevos vs. modificados utilizando el tipo incremental de dataform.

**Reglas de negocio en Capa Silver**

En la capa Silver solo se permiten implementar Reglas de Negocio Universales. Una regla es universal si aplica a todos los consumidores de datos de la organización sin excepción. Si una regla excluye datos que podrían ser útiles para otro departamento (ej. borrar pedidos "cancelados" que Logística necesita analizar, aunque Ventas no los cuente), esa regla NO debe aplicarse en Silver, sino en Gold.

| Tipo de regla | Descripción |
| :---- | :---- |
| Limpieza técnica | TRIM de espacios, formatos de fecha, deduplicación técnica, mayúsculas, tildes, etc. |
| Filtrado universal | Excluir registros de prueba, datos corruptos irrecuperables o fuera de alcance temporal histórico de la empresa |

### 4.3.3 Capa Gold {#4.3.3-capa-gold}

La capa **gold** es aquella capa que actúa como *Fuente de la Verdad* para la organización. En ella, los datos se reestructuran y agregan en modelos dimensionales orientados a procesos de negocio y entidades, no a sistemas informáticos operacionales. Está optimizada para el consumo de datos  orientados para el rendimiento de lectura y la facilidad de uso en herramienta de BI y análisis.

Los **principios rectores** de esta capa son los siguientes:

* **Usabilidad**: Esquemas intuitivos (estrella, copo de nieve) fáciles de entender por analistas.  
* **Consistencia**: Las métricas y KPIs se calculan aquí una sola vez para evitar discrepancias entre departamentos.  
* **Rendimiento:** Uso de tablas desnormalizadas y agregadas para minimizar *joins* costosos en tiempo de consulta.

**Modelo de datos** 

* **Enfoque de modelado:** *Esquema de Constelación*

* **Entidades principales**

  * **Tablas de hechos:** Las tablas de hechos contienen métricas numéricas y claves foráneas. El detalle de las tablas de hechos diseñadas para este proyecto puede localizarse en este [documento anexo](https://docs.google.com/spreadsheets/d/1X9dd0Yptvp5h3V3im03hV83M016uL2vErawV0te7KsE/edit?usp=sharing) \- Pestaña **Capa Gold Hechos**.

  * **Tablas de dimensiones:** Las tablas de dimensiones contienen atributos descriptivos. El detalle de las tablas de hechos diseñadas para este proyecto puede localizarse en este [documento anexo](https://docs.google.com/spreadsheets/d/1X9dd0Yptvp5h3V3im03hV83M016uL2vErawV0te7KsE/edit?usp=sharing)  \- Pestaña **Capa Gold Dimensiones**.

### 4.3.4 Capa Platinum {#4.3.4-capa-platinum}

La **capa platinum** o capa de exposición está dedicada a las necesidades específicas de integración o exportación que requieren formatos rígidos o listos para consumir fuera del entorno analítico. En general, contiene tablas totalmente desnormalizadas preparadas para alimentar sistemas de terceros o casos de uso muy específicos asegurando el rendimiento en la capa de lectura. Se utilizará para el análisis de cuentas incluyendo cálculos de KPIs y otras métricas específicas para este caso de uso y también para albergar los modelos de machine learning.

| Informe /Dashboard  | Origen datos | Formato salida | Actualización |
| ----- | ----- | ----- | ----- |
| Modelo Anomalías | Todos los análisis de cuentas | Modelo en BigQuery | Diario a las 9AM |
| BigQuery Conversational Agent | El agente obtendrá información de todos los análisis de esta capa para poder ofrecer el mejor servicio al usuario | Agente conversacional para usuarios | Diario a las 9AM |
| Booking Window | t\_fact\_bookings\_g | Vista en BigQuery | Diario a las 9AM |
| Travel Window | t\_fact\_bookings\_g | Vista en BigQuery | Diario a las 9AM |
| Cancelaciones | t\_fact\_bookings\_g | Vista en BigQuery | Diario a las 9AM |
| Tráfico y Conversión | Proviene de tablas agregadas extraidas de t\_fact\_bookings\_g y t\_fact\_web\_traffic\_conversion\_g | Vista en BigQuery | Diario a las 9AM |

Para más información, acceder al siguiente [mapa](https://drive.google.com/file/d/1bA4e84MWD7VBNbDwZHGL2ttrdoZ1TFT_/view?usp=sharing) ofrecido por Roiback para ayudar a entender los análisis de diagnósticos.

## 4.4. Modelo de datos físico y optimización {#4.4.-modelo-de-datos-físico-y-optimización}

Este apartado detalla la implementación física del modelo definido en la Capa Gold. Aquí se visualizan las relaciones entre las entidades listadas anteriormente, se define la estrategia de gestión histórica y las configuraciones de rendimiento.

### 4.4.1. Diagrama de Entidad-Relación (ERD) {#4.4.1.-diagrama-de-entidad-relación-(erd)}

En esta sección se desarrolla la representación visual del modelo de datos físico. Su objetivo es facilitar la comprensión de las relaciones entre las entidades, definir la cardinalidad de los cruces (1:N, N:N) y visualizar la estructura de claves (Primary Keys / Foreign Keys).

Este diagrama sirve como referencia principal para los desarrolladores y analistas a la hora de construir *queries* y navegar por el modelo de datos.

![][image4]

### 4.4.2 Estrategia de particionamiento y clustering {#4.4.2-estrategia-de-particionamiento-y-clustering}

Esta sección define la estrategia física de almacenamiento para:

* **Particionamiento:** Dividir las tablas grandes en segmentos lógicos (generalmente por tiempo) para habilitar el *partition pruning*, una técnica de lectura en la que se evita la lectura de particiones de datos irrelevantes en una consulta con la consiguiente ganancia en rendimiento y ahorro en coste.

* **Clustering:** Organizar físicamente los datos dentro de cada partición para acelerar filtros de alta granularidad y operaciones de JOIN. Esta técnica ofrece ventajas significativas en términos de ahorro de costes y mejora del rendimiento en consultas para campos críticos de uso habitual en dashboards como filtros.

**Estrategia a implementar**

Las tablas de dimensión no se clusterizarán y particionarán. Sin embargo, las tablas de hechos, se particionarán por los campos de fecha de modificación, y se clusterizarán por los campos de cadena de hotel y hotel.

**Guía de Diseño**

Para la selección de claves, se han seguido los siguientes principios:

* **Particionamiento (baja cardinalidad)**  
  * Se utiliza siempre un campo de fecha (DATE o TIMESTAMP) o un campo de muy baja cardinalidad (ej. Región). Se utilizarán los campos de fecha de modificación como técnica de partitioning.  
  * **Anti-patrón:** Nunca se particionaría por campos de alta cardinalidad (ej. User\_ID), ya que degradaría el rendimiento de escritura.

* **Clustering (alta cardinalidad)**  
  * Se utilizan campos frecuentes en las cláusulas WHERE (que no sean la fecha) y en las condiciones de JOIN. En este caso, se utilizará chain\_id y hotel\_id.  
  * El orden de las columnas de clustering importa: se colocarán primero las de menor cardinalidad (menos valores únicos).

# **5\. Seguridad, gobierno y cumplimiento** {#5.-seguridad,-gobierno-y-cumplimiento}

En esta sección se define el marco integral de seguridad y gobernanza del proyecto. Su objetivo es garantizar que la plataforma de datos sea segura por diseño, cumpla con las regulaciones vigentes y ofrezca mecanismos de control robustos sobre el acceso y uso de la información.

## 5.1. Organización de recursos y jerarquía {#5.1.-organización-de-recursos-y-jerarquía}

Esta sección desarrolla la estructura lógica y administrativa de los recursos en la nube. Una jerarquía bien diseñada es fundamental para garantizar el aislamiento de entornos, simplificar la imputación de costes por centro de coste y facilitar la herencia de políticas de seguridad desde la organización hacia los proyectos individuales

```shell
Organization: roiback.com
│	Project: roiback-dwh-ai-prod
│	Project: roiback-dwh-ai-dev
│  	Project: roiback-dwh-governance
```

**Estrategia de etiquetado (tags)**

Para garantizar la gobernanza, la imputación correcta de costes y la automatización de operaciones, se define un esquema de etiquetado obligatorio para todos los recursos desplegados en la nube. Estas etiquetas (metadatos clave-valor) permiten agrupar lógicamente recursos que pueden estar dispersos en diferentes proyectos o regiones, facilitando auditorías de seguridad y reportes financieros.

A continuación se definen las etiquetas que deben aplicarse vía Infraestructura como Código:

| Clave | Valores permitidos | Propósito / Uso | Obligatoriedad |
| ----- | ----- | ----- | ----- |
| *environment* | *dev, prod* | *Identificar la criticidad del entorno y aplicar reglas automáticas de firewall* | *Obligatorio* |
| *application* | *Nombre App* | *Agrupar todos los recursos que pertenecen a una misma solución lógica* | *Opcional* |

**Reglas de Aplicación**

* **Nomenclatura**: Todas las claves (*keys*) deben escribirse en minúsculas y usar guiones bajos (snake\_case).  
* **Herencia**: En la medida de lo posible, los recursos heredarán los tags definidos a nivel de Proyecto o Carpeta.  
* **Cumplimiento**: Se implementarán políticas de organización que impedirán el despliegue de recursos que no contengan las etiquetas marcadas como "Obligatorias".

## 5.2. Gestión de identidades y accesos a datos {#5.2.-gestión-de-identidades-y-accesos-a-datos}

En esta sección se detalla cómo se gestionan los usuarios y las cargas de trabajo, aplicando estrictamente el **principio de mínimo privilegio** y la **separación de funciones** a fin de imitar el daño potencial si una cuenta se ve comprometida por un atacante o por un error accidental. En este sentido:

* Sólo se asignará a cada identidad los permisos estrictamente necesarios para desempeñar su cometido.

* No se asignarán permisos a nivel de usuario individual, sino a través de grupos de seguridad y roles específicos por entorno.

* Se utilizarán cuentas de servicio (service accounts) específicas por microservicio, evitando el uso de roles Editor o Owner genéricos.

### 5.2.1 Estrategia de autenticación {#5.2.1-estrategia-de-autenticación}

En esta sección se definen los mecanismos técnicos para verificar la identidad de los actores. Se distingue radicalmente entre el acceso humano (usuarios) y el acceso programático (service accounts).

**Usuarios**

* **Federación:** La gestión de usuarios se centraliza vía *\#G SUITE / AZURE AD/Okta\#*. No se crean usuarios locales en la base de datos o consola cloud.

* **MFA:** Se requiere Autenticación Multifactor (MFA) obligatoria para cualquier acceso a la consola de administración.

**Service Accounts**

* **Identidad por microservicio:** Se creará una service account por componente. Se prohíbe compartir identidades entre distintos pipelines.  
* **Acceso keyless (sin claves)**: Se prohíbe la generación y descarga de claves estáticas (.json). En su lugar se deberá usar:

  * Workload Identity: Para recursos dentro de la red del proveedor cloud.  
  * Workload Identity Federation: Para recursos externos (GitHub Actions, servidores On-Premise).  
* **Naming convention**: *sa-servicio*.

### 5.2.2. Matriz de roles y permisos {#5.2.2.-matriz-de-roles-y-permisos}

En esta sección se definen los perfiles de acceso estándar. Se distingue entre permisos sobre el **Plano de Control** (Infraestructura: creación de buckets, tablas, encender máquinas,...) y el **Plano de Datos** (Contenido: lectura de tablas, ver información sensible,...).

| Rol  | Entorno | Plano Control | Plano Datos |
| :---- | :---- | :---- | :---- |
| *Data Engineer* | *dev* | Admin:  BigQuery, Dataform, Workflows, Service accounts, Secret Manager. Editor: Monitoring | \- BigQuery Admin \- Monitoring Editor \- Secret Manager Admin \- Service Account Token Creator \- Service Account User \- Viewer  |
| *Data Engineer* | *prod* | Viewer: BigQuery, Dataform, Dataflow, Workflows, Monitoring | \- BigQuery Data Viewer, \- BigQuer Job User, \- Dataform Viewer, \- Workflows Viewer, \- Monitoring Viewer |

### 

### 5.2.3. Gestión de secretos y credenciales {#5.2.3.-gestión-de-secretos-y-credenciales}

En esta sección se detalla la estrategia para proteger información sensible y eliminar su presencia en código fuente.

* **Almacenamiento:** Uso obligatorio de un gestor de secretos centralizado. En este caso se empleará *Secret Manager*.

* **Inyección:** Los secretos se inyectan en las aplicaciones como variables de entorno volátiles en tiempo de ejecución. Bajo ninguna circunstancia la información sensible será introducida de forma explícita en código o almacenada en variables de entorno sin cifrar.

* **Política de rotación**  
  * **Automática**: Rotación de credenciales de *\#herramienta/servicio\#* cada *\#XX días\#*.  
  * **Manual**: Rotación inmediata ante sospecha de compromiso.

**Detalle de secretos y credenciales**

| Secret ID  | Tipo | Descripción / Uso | Estrategia de rotación | Consumidores (servicios) |
| :---- | :---- | :---- | :---- | :---- |
| *sec-prod-sql-erp-pass* | *Credencial BBDD* | *Contraseña del usuario de lectura para la BBDD Oracle del ERP* | *Automática (90 días)* | *Pipeline ingest\_erp\_daily* |
| *sec-prod-ssh-sftp-key* | *SSH key (RSA)* | *Clave privada para acceder al servidor SFTP de proveedores* | *Manual (Anual)* | *Cloud Function fetch\_files* |

### 

### 5.2.4. Seguridad granular del dato {#5.2.4.-seguridad-granular-del-dato}

En esta sección se detallarían las políticas de seguridad granular para restringir la visibilidad de datos sensibles dentro de un mismo dataset o tabla, garantizando el cumplimiento de normativas de privacidad (GDPR) y políticas internas. Sin embargo, no es prioridad para este proyecto definir aún esta capa de seguridad granular del dato.

## 5.3. Estrategias de cifrado {#5.3.-estrategias-de-cifrado}

Este apartado detalla las medidas criptográficas implementadas para garantizar que los datos sean ininteligibles para cualquier actor no autorizado, protegiendo la confidencialidad e integridad de la información en todo momento.

### 5.3.1. Cifrado en tránsito {#5.3.1.-cifrado-en-tránsito}

* **Política**: Todo dato que se mueve a través de una red (sea pública o interna) debe viajar por un canal seguro.  
* **Protocolo**: *\#Se fuerza el uso de TLS 1.2 o superior para todas las conexiones.\#*  
* **Implementación**:  
  * **APIs y Web:** *\#HTTPS obligatorio (HSTS activado)\#.*  
  * **Bases de Datos**: *\#Conexiones JDBC/ODBC forzadas con SSL (sslmode=require)\#*.  
  * **Interconexión:** *\#Los túneles VPN/Interconnect utilizan IPsec para cifrar el tráfico entre On-Premise y la Nube\#*.

### 5.3.2. Cifrado en reposo {#5.3.2.-cifrado-en-reposo}

* **Política:** Todo dato almacenado en disco (Bases de datos, Data Lakes, Discos de VM, Backups) se cifra automáticamente antes de escribirse en el medio físico.  
* **Algoritmo:** *\#Estándar de la industria AES-256 (Advanced Encryption Standard)\#.*  
* **Cobertura:** El cifrado es transparente y se aplica a:  
  * *\#Archivos en Object Storage (Buckets).*  
  * *Tablas en Data Warehouse.*  
  * *Logs y archivos temporales ("spill to disk")\#*.

### 5.3.3. Gestión de claves de cifrado (KMS) {#5.3.3.-gestión-de-claves-de-cifrado-(kms)}

En esta sección se detalla quién posee y gestiona las claves que cifran los datos siendo de vital importancia para el cumplimiento regulatorio (GDPR/Soberanía del dato).

| Tipo de dato | Estrategia de claves | Descripción técnica | Justificación |
| :---- | :---- | :---- | :---- |
| *Datos estándar* | *GMEK* | *La nube gestiona y rota las claves automáticamente. El cliente no tiene control directo.* | *Simplicidad operativa y coste cero. Suficiente para datos no sensibles* |
| *Datos Sensibles (PII/Financiero)* | *CMEK* | *El cliente crea y custodia las claves en el KMS. La nube solo las usa con permiso explícito.* | *Requisito regulatorio. Permite el "Crypto-shredding" (borrado lógico instantáneo revocando la clave).* |
| *Secretos (Passwords)* | *Secret Manager* | *Claves específicas para credenciales, rotadas automáticamente.* | *Evitar hardcoding en aplicaciones.* |

## 

## 5.4. Seguridad de red y perímetro {#5.4.-seguridad-de-red-y-perímetro}

En esta sección se describe cómo se aísla y protege la infraestructura de datos a nivel de red detallando la topología de la nube privada virtual (VPC/VNet), la segmentación en subredes para reducir la superficie de ataque y los mecanismos de filtrado de tráfico (Firewalls, ACLs) que implementan una política de denegación por defecto (deny-by-default).

### 5.4.1. Arquitectura de red {#5.4.1.-arquitectura-de-red}

La arquitectura de red define la topología de red que alojará la plataforma en la cual se prioriza el uso de subredes privadas para los componentes de almacenamiento y procesamiento de datos, restringiendo la exposición a internet únicamente a los puntos de entrada necesarios (balanceadores de carga, hosts de bastiones,...).

**Especificaciones de red**

* **VPC/VNet CIDR**: *\#Rango de IP Global (Ej. 10.0.0.0/16)\#*  
* **Región principal**: *\#Región (ej. europe-west1)\#*  
* **Zonas de disponibilidad**: *\#Número (Ej. 3 zonas para alta disponiblidad)\#*

**Esquema de subredes**  
*\#Eliminar o reemplazar el esquema de subredes\#*

```shell
VPC: 10.0.0.0/16 (prod-data-platform-vpc)
├── Public Subnet 1: 10.0.1.0/24 (eu-west-1a) - NAT Gateway, Load Balancers
├── Public Subnet 2: 10.0.2.0/24 (eu-west-1b) - NAT Gateway, Load Balancers
├── Private Subnet 1: 10.0.10.0/24 (eu-west-1a) - App Servers, Lambda
├── Private Subnet 2: 10.0.11.0/24 (eu-west-1b) - App Servers, Lambda
├── Data Subnet 1: 10.0.20.0/24 (eu-west-1a) - Databases, Redshift
└── Data Subnet 2: 10.0.21.0/24 (eu-west-1b) - Databases, Redshift
```

### 5.4.2. Conectividad híbrida {#5.4.2.-conectividad-híbrida}

*\#Este apartado aplica si existe conexión con data centers on-premise. Si es 100% Cloud nativo, se puede eliminar\#*

En esta sección se detalla la extensión segura de la red corporativa hacia la nube. Se especifica el mecanismo de interconexión utilizado para garantizar que el tráfico entre el entorno on-premise y la nube no transite por la internet pública sin protección.

**Configuración de enlace**

* **Tipo de conexión**: *\#Ejemplos*  
  * *Opción A (Baja latencia / Alto caudal): Línea dedicada (Google Cloud Interconnect).*  
  * *Opción B (Coste eficiente): VPN Site-to-Site (IPSec) a través de internet\#*   
* **Ancho de banda provisionado**: *\#1 Gbps\#*  
* **Redundancia**: *\#Sí/No (Ej. Configuración Activo/Pasivo con failover automático).\#*

**Routing y DNS**

* **Protocolo:** *\#Ej. Se utilizará BGP (Border Gateway Protocol) para el intercambio dinámico de rutas.\#*   
* **Resolución de nombres:** *\#Ej. Se configurará Cloud DNS como DNS Forwarder para permitir la resolución de nombres de dominio internos desde la nube.\#*

###  5.4.3. Seguridad de red y controles {#5.4.3.-seguridad-de-red-y-controles}

En esta sección se detalla la implementación de controles de perímetro y segmentación interna aplicando el principio de defensa en profundidad, combinando firewalls sin estado (NACLs) y con estado (Security Groups) para micro-segmentar el tráfico.

**Firewalls y filtrado**

* **Security Groups (Firewalls de instancia):**  
  * *\#Ejemplo  \- Política: Denegar todo el tráfico entrante por defecto.\#*  
  * *\#Ejemplo \- Regla: Permitir tráfico al puerto 5432 (PostgreSQL) en la subnet “Data” sólo si proviene de la aplicación “Data”.\#*  
* **Network ACLs (Firewall de Subred)**:  
  * *\#Ejemplo \- Se utilizarán como capa adicional de seguridad para bloquear IPs maliciosas conocidas o aislar subredes completas en caso de incidente.\#*  
* **WAF (Web Application Firewall)**:  
  * *\#Ejemplo \- Estado: Activado / Desactivado.\#*  
  * *\#Ejemplo \- Alcance: Protege los puntos de acceso públicos (API Gateway, Dashboard de BI) contra ataques comunes (OWASP Top 10, SQL injection, XSS).\#*

**Whitelisting y acceso**

* **Acceso Administrativo:** *\#Ejemplo: Restringido a través de VPN Corporativa o Bastion Host. No se permite SSH/RDP directo desde Internet.\#*  
* **Whitelisting:**   
  * *\#IP\_Oficina (Acceso desarrolladores)\#*  
  * *\#IP\_Proveedor\_ETL (IPs de Fivetran, Airbyte,...).\#*

**Estrategia de segmentación (*tiering*)**

*\#Ejemplo: Se implementa una estrategia de 3 capas para aislar los datos:*

* ***Capa Presentación (Public):** Única capa expuesta a internet (vía Load Balancer). Solo acepta tráfico HTTPS (443).*  
* ***Capa Aplicación (Private):** Solo acepta conexiones desde la Capa Presentación. Aquí residen los servidores de procesamiento.*  
* ***Capa de Datos (Isolated):** El nivel más protegido. Solo acepta conexiones SQL/API desde la Capa Aplicación. Sin acceso a internet (salvo vía NAT para actualizaciones controladas).*

*\#*

## 5.5. Gobierno del dato {#5.5.-gobierno-del-dato}

Esta sección detalla los mecanismos automatizados para el descubrimiento de información sensible, la monitorización de la calidad y la gestión del ciclo de vida, asegurando que los datos sean localizables, comprensibles, fiables, seguros y auditables.

![][image5]

### 5.5.1. Gestión de metadatos y catálogo de datos {#5.5.1.-gestión-de-metadatos-y-catálogo-de-datos}

A continuación se presenta la estrategia para centralizar el conocimiento técnico y operativo de los activos de datos usando el Catálogo de Datos (Dataplex) para facilitar la búsqueda y el enriquecimiento de metadatos, evitando silos de conocimiento.

**Estrategia de Catalogación**

* **Herramienta**: Data Catalog (Knowledge Catalog)  
* **Alcance**: Indexación automática de metadatos de *BigQuery*.

**Enriquecimiento de metadatos**  
Se utilizarán plantillas de etiquetas (conocidas como *aspect types* en Knowledge Catalog) para añadir contexto de negocio a las tablas técnicas.

| Aspect type | Atributos | Aplicabilidad | Obligatoriedad |
| :---- | :---- | :---- | :---- |
| Gobierno | Data owner (email)Clasificación (confidencial, interno) | Nivel tabla | Obligatorio gold y platinum |
| Data classification | Dato público, interno, confidencial, restringido o financiero | Nivel columna | Obligatorio (si hay PII) |
| Data source | Fuente de los datos | Nivel tabla/columna | Obligatorio silver |

### 

**Automatización de Metadatos**  
Para garantizar que el catálogo se mantenga sincronizado con la realidad de los datos, se adopta un enfoque de metadata as code. La documentación y el etiquetado no se realizarán manualmente en la consola, sino que se definirán como código dentro de los pipelines de transformación.

* **Implementación Técnica**:

  * **Definición**: Los atributos de los *Entry Types* y los valores de los *Aspects* se declararán explícitamente en los archivos de configuración de la herramienta de transformación:  
    *\#Ejemplo dbt: Uso de propiedades meta y tags en los archivos schema.yml. Se utilizarán paquetes (ej. dbt-google-datacatalog-tag-manager) para propagar estos cambios a Knowledge Catalog en cada despliegue\#.*

    *\#Ejemplo Dataform: Uso del bloque config { bigquery: { labels: ... } } y documentación de columnas en los archivos .sqlx\#*.

* **Propagación (CI/CD)**: Durante el despliegue del pipeline (CD), el sistema aplicará automáticamente los cambios de metadatos en Knowledge Catalog. Si un desarrollador añade una columna nueva o cambia una definición de negocio en el código, el Catálogo se actualizará automáticamente sin intervención humana.

###  5.5.2. Glosario de negocio {#5.5.2.-glosario-de-negocio}

El glosario actúa como la capa semántica que traduce los nombres técnicos de las columnas a terminología de negocio comprensible vinculando cada término empresarial con los activos físicos de datos que lo contienen.

* **Herramienta**: Knowledge Catalog business glossary.  
* **Responsabilidad**: Data Stewards mapean los términos a las columnas físicas.

Para más detalle acerca de los términos de negocio, acceder al siguiente [inventario Data Glossary & Owners](https://docs.google.com/spreadsheets/d/12HMluPePuzoNx60x4S41upK-MksRzb3R_uELD_u2ZMM/edit?usp=sharing), que junto la colaboración de Roiback se ha podido obtener.

### 5.5.3.Linaje de datos y trazabilidad {#5.5.3.linaje-de-datos-y-trazabilidad}

El linaje del dato es la capacidad de rastrear y visualizar el flujo de la información a través de toda la plataforma. Esta sección define la estrategia para garantizar la trazabilidad extremo a extremo (*End-to-End*), desde el sistema origen hasta los cuadros de mando de consumo.

Disponer de un linaje actualizado es crítico para dos procesos operativos: el **análisis de Impacto** y el **análisis de Causa Raíz**. La estrategia de captura de linaje incluye:

* **Nivel de Granularidad:** Se requiere linaje a *nivel de tabla* para los datos críticos y PII, permitiendo saber exactamente qué campos alimentan un KPI.  
* **Herramienta:** Se utilizará *Google Knowledge Catalog (Data Catalog)* como repositorio central de metadatos.  
* **Visualización**: El grafo de linaje se consultará centralizadamente en *Dataform.*

### 5.5.4. Perfilado estadístico y calidad del dato {#5.5.4.-perfilado-estadístico-y-calidad-del-dato}

En esta sección se detalla los tests de perfilado estadístico y calidad de datos que se llevarán a cabo para asegurar la aptitud de los datos para el negocio a lo largo del tiempo.

**Matriz de configuración de reglas de calidad del dato**

Se definen las reglas deterministas que validará el cumplimiento de las 6 dimensiones de calidad del dato (integridad, unicidad, consistencia, validez, precisión, frescura) sobre las tablas principales de la *capa Gold* para detectar anomalías en la calidad del dato. Se usará para ello *assertions de Dataform y/o Data Quality jobs de Knowledge Catalog*. Se aplicarán reglas básicas como detectar nulos, duplicados o errores de formato. Inicialmente, sólo se tendrán en cuenta estas reglas de calidad a nivel técnico, así que se aplicarán en Dataform. Por el momento negocio de Roiback se centra en Glosario y Catálogo.

### 5.5.5. Políticas de ciclo de vida

Este apartado define las reglas de gestión del ciclo de vida de la información para equilibrar los costes de almacenamiento, el rendimiento de las consultas y los requisitos de cumplimiento legal.

Se establecen políticas automatizadas para mover los datos entre diferentes clases de almacenamiento o eliminarlos permanentemente cuando ya no aportan valor al negocio o expira su período de retención legal.

**Definición de Niveles de Almacenamiento**

* **Hot (Caliente):** Almacenamiento de alto rendimiento y coste más elevado. Para datos consultados frecuentemente (últimos 12-24 meses).  
* **Cold / Archive (Frío):** Almacenamiento de bajo coste y acceso lento (recuperación en horas). Para datos históricos que se guardan solo por auditoría legal.  
* **Delete (Borrado):** Eliminación física irreversible.

Sin embargo, inicialmente no se implementará ninguna política de ciclo de vida. En caso de que más adelante se necesite, se configurarán mediante reglas nativas de la nube  *BigQuery Partition Expiration* para asegurar que la ejecución sea automática y no dependa de intervención humana.

## 5.6. Cumplimiento y normativas {#5.6.-cumplimiento-y-normativas}

Este apartado identifica el marco legal, regulatorio y los estándares de industria que impactan directamente en el diseño técnico de la solución. El objetivo del mismo es mapear cada requisito normativo con un Control Técnico Compensatorio específico, demostrando que la arquitectura no solo es funcional, sino que cumple con las obligaciones de seguridad, privacidad y soberanía del dato vigentes.

### 5.6.1. Residencia y soberanía del dato {#5.6.1.-residencia-y-soberanía-del-dato}

En cumplimiento con las normativas de soberanía de datos (específicamente GDPR en la UE), este apartado define explícitamente la ubicación física de la infraestructura de almacenamiento y procesamiento.

| Tipo de recurso | Región cloud | Ubicación física | Justificación |
| ----- | ----- | ----- | ----- |
| *Data warehouse* | *EU multiregión* | *UE* | *Jurisdicción primaria de los datos. Hasta la capa Gold los datos se mantendrán en EU multiregión.* |
| *Data warehouse* | *europe-west1* | *Bélgica (UE)* | *Hasta capa modelos de ML y uso de agentes de IA los datos se mantendrán en europe-west1* |

### 5.6.2. Matriz de cumplimiento normativo {#5.6.2.-matriz-de-cumplimiento-normativo}

En esta sección se detalla el mapeo de algunos de los requisitos legales y estándares de industria aplicables.

**Normativas Aplicables**

| Normativa | Requisito | Control  |
| :---- | :---- | :---- |
| *GDPR (RGPD)* | *Art. 32 \- Seguridad del tratamiento* | *Implementación de Cifrado AES-256 en reposo (BD) y TLS 1.2+ en tránsito.* |
| *EU AI Act* | *Art. 50 \- Obligaciones de transparencia (Sistemas de IA)* | *Marcado de agua o avisos visibles en la UI indicando que el contenido/decisión fue generado por IA.* |
| *EU AI Act* | *Art. 10 \- Gobierno de datos y gestión (Sistemas de alto riesgo)* | *Validación de sesgos en los datasets de entrenamiento y registro (logging) de la trazabilidad del modelo.* |
| *ISO 27001 (Estándar)* | *A.12.6.1 \- Gestión de vulnerabilidades técnicas* | *Escaneos de seguridad automatizados (SAST/DAST) en el pipeline de CI/CD antes de desplegar.* |

# **6\. Estrategia operativa (DevOps)** {#6.-estrategia-operativa-(devops)}

Esta sección define el marco operativo que garantiza la agilidad, la estabilidad y la calidad del desarrollo. Se adopta una filosofía DataOps, aplicando prácticas de ingeniería de software (control de versiones, pruebas automáticas, CI/CD) al ciclo de vida de los datos, con el objetivo de reducir el tiempo de entrega y minimizar los errores en producción.

## 6.1. Estándares y prácticas de ingeniería {#6.1.-estándares-y-prácticas-de-ingeniería}

### 6.1.1. Convenciones de nomenclatura {#6.1.1.-convenciones-de-nomenclatura}

El objetivo de estas convenciones es garantizar la consistencia, la predictibilidad y la fácil identificación de los recursos a lo largo de todo el ciclo de vida del proyecto.

#### 6.1.1.1 Recursos cloud (infrastructura) {#6.1.1.1-recursos-cloud-(infrastructura)}

* **Patrón general:**  {environment}\_{project}\_{resource-type}\_{purpose}\_{number}  
* **Restricciones:** Se prioriza el uso de minúsculas y guiones medios para recursos de red/almacenamiento, y guiones bajos donde el proveedor no admita guiones medios (ej. BigQuery).

**Diccionario de abreviaturas**

| Tipo | Abreviatura | Descripción |
| ----- | ----- | ----- |
| Environment | dev, prod | Entorno de despliegue |
| Storage | gcs | Object storage bucket |
| *Compute* | *vm, gke, func, run* | *Recursos de cómputo* |
| Data | bq | Bases de datos |
| *Network* | *vpc, sb, fw* | *Networking* |
| Messaging | Ps (PubSub), kafka, topic | Colas y mensajería |

#### 6.1.1.2 Objetos de Datos {#6.1.1.2-objetos-de-datos}

* **Estándar**: Se impone estrictamente *snake\_case (minúsculas y guiones bajos)*, usando nombres descriptivos en inglés evitando palabras reservadas en SQL.

* **Patrón de tablas:** *t\_{entity}\_{suffix\_layer}\#*

* **Patrón de columnas:** snake\_case. 

**Diccionario de abreviaturas**

| Capa | Sufijo/prefijo | Descripción |
| ----- | ----- | ----- |
| *Bronze* | *\_b* | *Data crudo* |
| *Silver* | *\_s* | *Dato limpio y normalizado* |
| *Gold* | *\_g* | *Dato modelado* |
| *Platinum* | *\_p* | *Capa exposición*  |
| *Gold (dim)* | *t\_dim\_* | *Tabla maestra de entidad* |
| *Gold (fact)* | *t\_fact\_* | *Tabla transaccional métrica* |
| *Vistas* | *vw\_* | *Lógica de negocio encapsulada* |

## 6.2. Infraestructura como código (IaC) {#6.2.-infraestructura-como-código-(iac)}

En este diseño se adopta un enfoque estricto de infraestructura como código, esto es, el aprovisionamiento, configuración y gestión de los recursos en la nube (buckets, datasets, permisos IAM, redes,...) se realiza exclusivamente mediante archivos de definición legibles por máquina, y nunca mediante configuración manual en la consola del proveedor cloud.

Este enfoque garantiza la reproducibilidad de los entornos, la auditoría de cambios y facilita la recuperación ante desastres.

### 6.2.1. Estrategia y herramientas {#6.2.1.-estrategia-y-herramientas}

* **Herramienta Estándar**: Se utilizará Terraform como herramienta de orquestación agnóstica a la nube.  
* **Lenguaje**: HCL (HashiCorp Configuration Language).  
* **Principio de Inmutabilidad**: Se prohíben los cambios manuales ("Hotfixes") en la infraestructura productiva. Si se requiere un cambio, se modifica el código, se hace commit y se desplegará mediante el pipeline.

### 6.2.2. Gestión del Estado {#6.2.2.-gestión-del-estado}

El archivo de estado (terraform.tfstate) es el mapeo que vincula el código con la realidad en la nube. Dado que contiene información sensible, se aplican las siguientes reglas:

* **Backend Remoto**: El estado NO se guarda en local ni en el repositorio Git. Se almacena en un Bucket de almacenamiento seguro con versionado activado.  
* **Bloqueo de estado**: Se implementa un mecanismo de bloqueo (nativo en GCS) para impedir que dos ingenieros o pipelines intenten modificar la infraestructura simultáneamente y corrompan el estado.  
* **Cifrado**: El archivo de estado está cifrado en reposo.

### 6.2.3. Modularización y reutilización {#6.2.3.-modularización-y-reutilización}

Para evitar la duplicación de código y garantizar el cumplimiento de estándares se utilizará una arquitectura basada en módulos.

* **Módulos Raíz**: Definen la arquitectura específica de cada entorno.  
* **Módulos Reutilizables** **(compartidos)**: Librería de componentes pre-configurados y securizados.

*\#Añadir un apartado convenciones de nomenclatura si aplica en la [sección 6.1.1](#6.1.1.-convenciones-de-nomenclatura)\#*

## 

## 6.3. Estrategia de CI/CD y gestión de versiones {#6.3.-estrategia-de-ci/cd-y-gestión-de-versiones}

La automatización del ciclo de vida del desarrollo es fundamental para garantizar entregas fiables. Este apartado define cómo se gestiona el código fuente, cómo colaboran los desarrolladores y cómo se promocionan los cambios entre entornos de forma segura y auditada.

## 6.3.1. Control de versiones {#6.3.1.-control-de-versiones}

* **Plataforma**: GitLab  
* **Estrategia de repositorios**: *\#Elegir una de las siguientes\#*  
  * Opción 1: Monorepo \- Todo en un repositorio  
  * Opción 2: Multi Repo \- Repositorio por componente  
* **Convención de nomenclatura**: *\#Elegir cómo será el estándar\#*

Se recomienda seguir el estándar [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) para automatizar el versionado semántico y la generación de Changelogs.

###  6.3.2. Estrategia de branching (flujo de trabajo) {#6.3.2.-estrategia-de-branching-(flujo-de-trabajo)}

Dado que los proyectos de datos requieren iteración continua se adopta el modelo *\#GitHub Flow / Gitflow/ Trunk-Based Development\#*. *\#Detallar en qué consiste el modelo elegido y modificar el diagrama adjunto\#*.

![][image6]

**Estructura de ramas**

```shell
main (producción) 
├── develop (integración) 
│ ├── feature/nueva-funcionalidad 
│ ├── feature/otra-funcionalidad 
│ └── hotfix/fix-critico 
└── release/v1.2.0
```

**Propósito y políticas de protección**

* **main**: *\#Contiene el código productivo verificado. Protegida, requiere PR aprobado, no permite force push\#*  
* **develop**: *\#Entorno de integración para nuevas funcionalidades. Protegida, requiere PR aprobado\#*  
* **feature branches**: *\#Ramas temporales para desarrollos específicos que se eliminan tras el merge exitoso. Sin protección, se borran tras merge\#*

### 6.3.3. Pipeline de CI/CD {#6.3.3.-pipeline-de-ci/cd}

* **Herramienta**: *\#GitHub Actions / GitLab CI / Jenkins / Azure DevOps / Cloud Build*\#.  
* **Enfoque:** *\#Pipeline as Code, La definición del pipeline reside en el propio repositorio (ej. archivo .yaml)\#.*

**Matriz de etapas del pipeline**

| Stage | Trigger | Acciones | Objetivo |
| :---- | :---- | :---- | :---- |
| *Build & CI* | *Push a cualquier rama* | *Lint, unit tests, security scan* | *Asegurar que el código nuevo es limpio, seguro y no rompe la lógica básica* |
| *Delivery* | *Merge a develop o main* | *Plan/Dry run* | *Validar que los cambios se pueden desplegar técnicamente sin errores* |
| *Release* | *Aprobación manual o tag* | *Deploy prod: Aplicar cambios de IaCDocs generation: actualizar documentación de linaje y catálogo* | *Puesta en valor para el usuario final* |

## 6.4. Observabilidad {#6.4.-observabilidad}

En esta sección describimos la estrategia de monitorización a implementar en la que no sólo se vigila la salud de los servidores sino también la salud del dato, el rendimiento de los pipelines y el coste acumulado. El objetivo de esos sistemas es la detección de anomalías (retrasos, caída de volumen, esquemas rotos) antes de que impacten en los informes de negocio, basándose en los tres pilares de la observabilidad: Métricas, Logs y Trazas.

### 6.4.1. Definición de métricas {#6.4.1.-definición-de-métricas}

Para evaluar objetivamente la salud de la plataforma, se definen una serie de métricas clave (KPIs). Estas métricas establecen la línea base del rendimiento normal y sirven de disparador para las alertas definidas posteriormente. Las métricas se clasifican en tres dimensiones: **Operativas** (rendimiento del pipeline), de **Calidad** (fiabilidad del dato) y de **Infraestructura/Coste** (eficiencia).

#### 6.4.1.1 Métricas operativas {#6.4.1.1-métricas-operativas}

Estas métricas miden el rendimiento y la fiabilidad del proceso de movimiento de datos.

| Métrica | Definición | Umbral de alerta |
| :---- | :---- | :---- |
| Tasa de error | Porcentaje de ejecuciones de DAGs o Jobs fallidos respecto al total en una ventana de tiempo. | \> 5% en 1 hora |
| Duración del pipeline | Tiempo total de ejecución de un flujo crítico (End-to-End). | \> 120% del promedio semanal |

#### 

#### 6.4.1.2 Métricas de calidad del dato {#6.4.1.2-métricas-de-calidad-del-dato}

Métricas de calidad e interpretación de KPIs (e.g. por Booking Window):

| Escenario | TTV | RN | Bookings | ADR | LoS | ABV | Lead time | Interpretación |
| ----- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | ----- |
| Escenario 1 | ↓ | ↑ | ↑↑ | ≈ | ↓↓ | ↓↓ | ≈ | Se decrece porque las estancias caen drásticamente. Hay más reservas pero mucho más cortas, a igual ADR. |
| Escenario 2 | ↑ | ↑ | ↑ | ↑ | ≈/↑ | ↑ | ↑ | Crecimiento sano y equilibrado: más volumen, mejor precio y mayor anticipación. |
| Escenario 3 | ↑ | ↓ | ↓ | ↑↑ | ↑ | ↑↑ | ↓ | El ingreso crece solo por precio; menos reservas pero más largas y caras. Riesgo de pérdida de cuota. |
| Escenario 4 | ↑ | ↑↑ | ↑↑ | ↓ | ≈ | ↓ | ↓ | Crecimiento basado en volumen y descuentos, con presión clara sobre el margen. |
| Escenario 5 | ≈ | ↓ | ↓ | ↑ | ≈ | ↑ | ↓ | Estancamiento aparente: el precio sostiene el ingreso, pero la demanda se debilita. |
| Escenario 6 | ↓↓ | ↓↓ | ↓↓ | ≈ | ≈ | ≈ | ↓ | Caída estructural de la demanda directa; el precio ya no compensa. |
| Escenario 7 | ↑ | ↑ | ↑ | ↑ | ≈ | ↑ | ↓↓ | Buen resultado actual muy dependiente del last minute, con alta volatilidad futura. |
| Escenario 8 | ≈ | ≈ | ↓ | ≈ | ↑↑ | ↑ | ↑ | Menos reservas pero estancias mucho más largas; especialización del canal. |
| Escenario 9 | ↑ | ↑ | ↑ | ≈ | ≈ | ≈ | ↓ | Rebote reciente tras periodo débil; mejora aún táctica y no consolidada. |
| Escenario 10 | ↓ | ↓ | ↓ | ↓ | ↓ | ↓ | ↓ | Deterioro completo del canal directo en volumen, valor y anticipación. |

#### 6.4.1.2 Métricas de infrastructura {#6.4.1.2-métricas-de-infrastructura}

Estas métricas miden la saturación del sistema y la eficiencia financiera.

| Métrica | Definición | Umbral de alerta |
| :---- | :---- | :---- |
| Uso de slots/cómputo | Cantidad de unidades de computación (ej. BigQuery Slots / vCPUs) utilizadas concurrentemente | \>80% de la cuota asignada |
| Bytes procesados | Volumen de datos escaneados por consultas SQL (proxy de coste). | Queries unitarias \>10 TB |
| Coste diario proyectado | Gasto acumulado del vía vs presupuesto diario asignado | \>100% del presupuesto |

### 6.4.2. Estrategia de monitorización y dashboards {#6.4.2.-estrategia-de-monitorización-y-dashboards}

A continuación, se detallan las herramientas y paneles de control que permitirán visualizar el estado del sistema en tiempo real. El objetivo de los mismos es la centralización de la información técnica y de negocio en una vista unificada.

**Stack de monitorización**

* **Herramienta principal**: *Google Cloud Monitoring*.  
* **Gestión de errores**: *Google Error Reporting* para agrupación automática de stack traces.

**Dashboards clave**

| Dashboard | Descripción y propósito | Métricas Clave |
| :---- | :---- | :---- |
| Pipelines health | Visión general del estado de los flujos de datos. | Tasa de éxito/fallo de DAGs, duración de job, retraso (lag) en ingesta. |
| FinOps / Costes | Control de gasto acumulado. | Coste diario por servicio, conste por consulta SQL, proyección a fin de mes. |

### 6.4.3. Estrategia de logging {#6.4.3.-estrategia-de-logging}

En esta sección se define una estrategia de centralización y retención de logs que cumpla con los requisitos legales y operativos y que agilice el diagnóstico de incidencias y la auditoría de seguridad.

**Configuración de logs**

* **Centralización**: Todos los componentes enviarán sus logs a *Cloud Logging*.  
* **Formato**: Se impone el uso de Structured Logging (JSON) para facilitar consulta y el filtrado automático (evitar texto plano).  
* **Nivel de log**:  
  * **Producción**: INFO (Operativa normal) y ERROR.  
  * **Dev:** DEBUG (Para trazabilidad profunda).

6.4.4. Matriz de alertas y respuestas

Para evitar la *fatiga por alertas* (ignorar avisos por exceso de ruido), se define una matriz de severidad clara basada en las métricas anteriores. Solo las incidencias que requieren acción humana inmediata despertarán al ingeniero; el resto se registrarán para revisión pasiva.

**Política de notificación**

* **Canales:** principalmente Slack data-alerts, y, sólo en caso requerido, email corporativo.  
* **Automatización:** *En cuanto se detecte una anomalía en los datos o haya un error de código, el técnico será alertado inmediatamente.*

Aún queda pendiente definir la matriz de severidad. Como prioridad hay que identificar anomalías en los datos y notificar inmediatamente mediante slack.

# **7\. Estrategia de validación y pruebas** {#7.-estrategia-de-validación-y-pruebas}

El propósito de esta sección es definir el marco de trabajo para garantizar que la arquitectura implementada cumple con los requisitos funcionales, técnicos y de calidad del dato definidos previamente. El enfoque se basa en una estrategia de *data testing* que cubre desde la ingesta hasta el consumo final, asegurando la integridad, seguridad y rendimiento del stack tecnológico.

## 7.1. Pruebas unitarias {#7.1.-pruebas-unitarias}

Este apartado describe la fase de validación de las funciones de transformación y lógica de negocio a nivel atómico para asegurar que cada pieza (SQL, Python, IaC) funcione de forma aislada.

Las pruebas unitarias se detallan en el siguiente [documento](https://docs.google.com/spreadsheets/d/1wJgx3ql0A97BH3bMd4Ud3F7PPprVQK617WE3kPT-ngk/edit?usp=drive_link) (pestaña Pruebas Unitarias) para simplificar el presente documento.

## 7.2. Pruebas de integración {#7.2.-pruebas-de-integración}

Este apartado describe la fase de validación de los componentes de la solución propuesta en conjunto dentro de los pipelines, verificando la conectividad y el flujo de datos entre las distintas capas.

Las pruebas unitarias se detallan en el siguiente [documento](https://docs.google.com/spreadsheets/d/1wJgx3ql0A97BH3bMd4Ud3F7PPprVQK617WE3kPT-ngk/edit?usp=drive_link) (pestaña Pruebas de Integración) para simplificar el presente documento.

## 7.3. Pruebas de calidad del dato {#7.3.-pruebas-de-calidad-del-dato}

En este apartado se detallan aquellas pruebas que más allá de la funcionalidad técnica aseguran que el contenido de la arquitectura de datos es confiable. Se centran en el cumplimiento de los contratos de datos y las expectativas de negocio sobre la información.

Las pruebas de calidad del dato se detallan en el siguiente [documento](https://docs.google.com/spreadsheets/d/1wJgx3ql0A97BH3bMd4Ud3F7PPprVQK617WE3kPT-ngk/edit?usp=drive_link) (pestaña Calidad del dato).

## 7.4. Pruebas de carga y rendimiento {#7.4.-pruebas-de-carga-y-rendimiento}

En este apartado se detallan las pruebas que validan el comportamiento de la arquitectura diseñada bajo condiciones de estrés, grandes volúmenes de datos y concurrencia. El objetivo es asegurar que las estrategias de particionamiento y clústering definidas en la [sección 4.4.3](#4.4.2-estrategia-de-particionamiento-y-clustering) son efectivas.

Las pruebas de carga y rendimiento se detallan en el siguiente [documento](https://docs.google.com/spreadsheets/d/1wJgx3ql0A97BH3bMd4Ud3F7PPprVQK617WE3kPT-ngk/edit?usp=drive_link) (pestaña Pruebas de carga).

## 7.5. Pruebas de seguridad y acceso {#7.5.-pruebas-de-seguridad-y-acceso}

En este apartado se describen las pruebas de validación de los controles de seguridad definidos en la [Sección 5](#5.-seguridad,-gobierno-y-cumplimiento), asegurando que la información sensible está protegida y que sólo los roles autorizados pueden acceder a los datos correspondientes.

Las pruebas de seguridad y acceso se detallan en el siguiente [documento](https://docs.google.com/spreadsheets/d/1wJgx3ql0A97BH3bMd4Ud3F7PPprVQK617WE3kPT-ngk/edit?usp=drive_link) (pestaña Seguridad y Acceso).

## 7.6. Pruebas de aceptación de usuario (UAT) {#7.6.-pruebas-de-aceptación-de-usuario-(uat)}

En este apartado se detallan las pruebas para llevar a cabo la última fase de validación donde los usuarios de negocio confirman que los casos de uso descritos en el apartado 2.3 resuelven sus necesidades y que el modelo de datos es útil para el análisis final.

Las pruebas de aceptación de usuario (UAT) se detallan en el siguiente [documento](https://docs.google.com/spreadsheets/d/1wJgx3ql0A97BH3bMd4Ud3F7PPprVQK617WE3kPT-ngk/edit?usp=drive_link) (pestaña UAT).

# **8\. Estrategia FinOps** {#8.-estrategia-finops}

Esta sección detalla la estrategia para garantizar la sostenibilidad económica del proyecto. Se definen las estimaciones de costes, los mecanismos de control presupuestario y la gestión de límites de recursos (cuotas) para evitar sorpresas en la facturación y paradas de servicio por agotamiento de capacidad.

## 

## 8.1. Estimación de costes {#8.1.-estimación-de-costes}

A continuación se detalla la estimación del coste mensual esperado de la solución en producción, desglosados por los costes fijos (licencias, instancias reservadas,...) y variables (almacenamiento, computación bajo demanda,...).

Esta estimación se basa en la [calculadora oficial de GCP](https://cloud.google.com/products/calculator?hl=en) y asume un crecimiento de datos del 10% anual. 

| Servicio | Métrica de cobro | Consumo estimado | Coste estimado (€/mes) |
| :---- | :---- | :---- | :---- |
| BigQuery | TB procesados (analysis) | 10 TB | \~300€ |
| Orquestador (Workflows) | Instancia/hora | Ejecución 1 vez al día | \~1€ |

**Disclaimer:** Esta estimación no es un presupuesto cerrado y existen variables fuera del control de la ingeniería (volumen de datos futuro, consultas masivas por usuarios, subidas de precio del proveedor) que pueden alterar la factura. Se recomienda la revisión mensual y ajuste de presupuestos.

## 8.2. Política de presupuestos y gobernanza financiera {#8.2.-política-de-presupuestos-y-gobernanza-financiera}

Habiendo definido las herramientas de monitorización y los KPIs financieros en el apartado [6.4. Observabilidad](#6.4.-observabilidad), esta sección establece las reglas de negocio que regirán el control del gasto. Aquí se definen los límites presupuestarios aprobados, la estrategia de imputación de costes y el protocolo de actuación ante desviaciones.

Aún queda por definir la siguiente tabla de presupuestos por parte de Roiback. Se rellenará a lo largo del proyecto.

**Definición de presupuestos**

| Ámbito | Presupuesto mensual  | Acción al superar el 100% |
| :---- | :---- | :---- |
| Producción | XXX€ | TBD |
| Desarrollo | XXX€ | TBD |

**Estrategia de Análisis de Costes en BigQuery**  
Se podrá desplegar un dashboard financiero en Data Studio conectado a INFORMATION\_SCHEMA. JOBS\_BY\_PROJECT para monitorizar el coste exacto por consulta (total\_bytes\_billed) y atribuir costes a usuarios o procesos específicos.

## 8.3. Gestión de límites de consumo y cuotas {#8.3.-gestión-de-límites-de-consumo-y-cuotas}

En esta sección se deberían definir los controles que bloquearán la ejecución de procesos no controlados para evitar costos no esperados debidos a errores humanos (i.e. queries mal formadas) o problemas técnicos (i.e. bucles infinitos en funciones). A diferencia de las alertas de presupuesto que sólo notifican, estos controles bloquearán la ejecución del proceso si supera el umbral definido.

Inicialmente no se gestionará ningún límite, pero queda abierto para que se puedan implementar a lo largo del proyecto.

# **9\. Conclusiones y próximos pasos** {#9.-conclusiones-y-próximos-pasos}

El presente diseño cubre los requisitos establecidos y ofrece una base sólida para la implementación de la plataforma del dato de Roiback.

**Próximos pasos inmediatos**

1. Aprobación formal de este documento por parte de Roiback.  
2. Creación de los proyectos necesarios para iniciar la implementación.  
3. Teniendo en cuenta el **Roadmap** definido en la propuesta con alguna mejora en tiempos, se iniciará la implementación de la arquitectura TO-BE

| About Devoteam  Devoteam is a tech consulting firm specialised in cloud, cybersecurity, data, and sustainability. Tech Native for over 25 years, Devoteam guides businesses through sustainable digital transformation to unlock their full potential. With over 10,000 employees in more than 25 countries across Europe, the Middle East, and Africa, Devoteam is committed to putting technology at the service of people. To realise this vision, we partner with the top cloud platforms in the world, Microsoft Azure, Google Cloud, and AWS.  |
| :---- |