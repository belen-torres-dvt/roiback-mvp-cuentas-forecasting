may 27, 2026
Roiback - Daily 
Invitado [Jose Ortuño](mailto:jose.ortuno@devoteam.com) [Daniel ACOSTA](mailto:daniel.acosta@devoteam.com) [Juan Ezquerro](mailto:juan.ezquerro@devoteam.com) [Ana Martín](mailto:ana.martin@roiback.com) [Urbano Llamas](mailto:urbano.llamas@devoteam.com) [Belen Torres](mailto:belen.torres@devoteam.com) [otelo.pons@hbxgroup.com](mailto:otelo.pons@hbxgroup.com)
Archivos adjuntos [Roiback - Daily ](https://calendar.google.com/calendar/event?eid=NWt0bWI2aDJ0MDZiZmx2N21lNWhsZ2JnazJfMjAyNjA1MjdUMDczMDAwWiB1cmJhbm8ubGxhbWFzQGRldm90ZWFtLmNvbQ)
Registros de la reunión [Transcripción](https://docs.google.com/document/d/1grF0LIVjAcfjLRRpFKBQRAdebpxKrPe6c6cAwVWK4SY/edit?usp=drive_web&tab=t.d0s4cfrm3x1g) 


Resumen
Revisión técnica de arquitectura de datos y modelos de inteligencia artificial con planificación estratégica de costes.

Arquitectura y normalización datos
La arquitectura integra una capa Platinum para métricas, evitando duplicados en Bookings. Se estandarizarán los dominios y códigos de país para asegurar consistencia analítica.

Modelos inteligencia artificial
El diseño de inteligencia artificial incorpora clustering de comportamiento y detección de anomalías mediante modelos ARIMA. Se acordó utilizar el clustering para facilitar comparativas entre hoteles similares.

Optimización costes operativos
Se definió una estructura de dos niveles para gestionar el consumo de recursos en BigQuery. Un equipo dedicado preparará una propuesta detallada sobre métricas y niveles de servicio.

Califica este resumen: Útil o Poco útil


Próximos pasos
[Belen Torres] Revisar vistas: Examinar las vistas nuevas creadas en el proyecto para verificar si contienen los cálculos necesarios.
[Belen Torres] Enviar requisitos: Comunicar mediante el chat los campos y tablas necesarios para los cruces de datos.
[Otelo Pons] Confirmar lógica mercado: Verificar el origen del campo de país o mercado para asegurar la precisión del mapeo.
[Jose Ortuño] Refinar clustering: Analizar la utilidad del clustering y la estrategia de comparativa de hoteles sugerida.
[Daniel ACOSTA, Ana Martín, Jose Ortuño] Definir niveles servicio: Elaborar una propuesta de niveles de servicio y métricas para diferentes grupos de cadenas hoteleras.


Detalles
Introducción a la sesión: Belen Torres da inicio a la reunión tras una breve interacción casual, señalando que la agenda incluye la revisión de los diagramas sobre los modelos de inteligencia artificial preparados por Jose Ortuño, además de consultas sobre la estructura de datos actual (00:00:25).
Estructura de datos y capa Platinum: Belen Torres explica cambios en la arquitectura de datos, indicando que han decidido separar los cálculos de las métricas en una capa denominada "Platinum" para procesarlos por fecha. Se han añadido a la tabla de Google Analytics Accounts los campos necesarios para los cálculos de tasas de conversión y métricas web, evitando así duplicados identificados previamente en la tabla de Bookings (00:01:57).
Mapeo de mercado y país: Otelo Pons aclara que el campo "market" en la tabla de Bookings no es el adecuado para los análisis de mercado, siendo necesario utilizar el código de país derivado de la IP del usuario. Se detalla que para estandarizar esta información al formato "Country BI", es necesario realizar un cruce mediante una tabla de mapeo ISO específica (00:05:18).
Consolidación de dominios y URLs: Otelo Pons expone la complejidad de normalizar los dominios provenientes de GA4 y Bookings, dado que los "host names" pueden variar significativamente. Para permitir el cruce de datos entre webs corporativas y de hoteles individuales, es necesario traducir todas las URLs a un dominio único, asegurando la consistencia en el análisis a nivel de cadena (00:07:46).
Filtrado de eventos y métricas: Otelo Pons detalla que en las vistas "Daily Web Sessions" se han filtrado únicamente los eventos de interés, eliminando datos redundantes como los eventos de "scroll" para optimizar el volumen de información. Respecto a la ubicación del cliente, Otelo Pons y Belen Torres acuerdan verificar la lógica para distinguir correctamente entre el "IP country code" (país de la IP) y el "Country code" (datos del formulario) (00:11:46).
Modelado de inteligencia artificial: Jose Ortuño presenta los diagramas para los modelos de IA, enfocándose en el clustering y la detección de anomalías. Para el clustering, se propone utilizar métricas de comportamiento (como estacionalidad, reservas en fin de semana y porcentaje de mercado nacional) en lugar de características físicas del hotel. Para la detección de anomalías, se utilizará un modelo ARIMA que permita identificar desviaciones sobre las series temporales de cada hotel (00:15:45).
Arquitectura de alertas y agente conversacional: Jose Ortuño explica el flujo técnico propuesto: los resultados se almacenan en tablas de BigQuery, el orquestador Workflow gestiona la detección, y un componente de "Cloud Task" actúa como búfer para regular las llamadas a Gemini, evitando sobrecargas antes de enviar la alerta vía Slack a través de Cloud Run. El agente conversacional tendrá acceso a tablas de hechos, glosarios y consultas verificadas para responder preguntas de las usuarias a través de la API de Conversational Analytics (00:21:19).
Debate sobre la utilidad del clustering: Otelo Pons cuestiona la utilidad práctica del clustering en el contexto de la detección de anomalías. Jose Ortuño argumenta que esta información es valiosa para que el agente conversacional pueda analizar hoteles similares cuando se produce una anomalía, permitiendo comparar el desempeño. Otelo Pons insiste en que el sistema debe ofrecer conclusiones directas sin obligar a la persona usuaria a realizar comparaciones manuales (00:25:03).
Estrategia de costes y niveles de servicio: Daniel Acosta plantea preocupaciones sobre el consumo de recursos en BigQuery y propone un sistema de dos niveles (tiers). El nivel 1, automático y diario, estaría destinado a las cadenas principales, mientras que el nivel 2 sería configurable por las usuarias para optimizar costes, permitiéndoles seleccionar qué métricas calcular y con qué frecuencia (00:27:54).
Cierre y planificación de la propuesta técnica: Ana Martín respalda la importancia del clustering para hoteles nuevos sin historial de datos. Ante la necesidad de definir los costes y la viabilidad técnica, Daniel Acosta, Jose Ortuño y Ana Martín acuerdan reunirse por separado para preparar una propuesta sobre las métricas y los niveles de servicio, dando por concluida la reunión (00:30:32).


Revisa las notas de Gemini para asegurarte de que sean precisas. Obtén sugerencias y descubre cómo Gemini toma notas
Cómo es la calidad de estas notas específicas? Responde una breve encuesta para darnos tu opinión; por ejemplo, cuán útiles te resultaron las notas.
