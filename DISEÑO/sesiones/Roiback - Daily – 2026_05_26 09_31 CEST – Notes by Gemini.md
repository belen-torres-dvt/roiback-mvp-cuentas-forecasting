may 26, 2026
Roiback - Daily 
Invitado [Jose Ortuño](mailto:jose.ortuno@devoteam.com) [Juan Ezquerro](mailto:juan.ezquerro@devoteam.com) [Ana Martín](mailto:ana.martin@roiback.com) [Urbano Llamas](mailto:urbano.llamas@devoteam.com) [Belen Torres](mailto:belen.torres@devoteam.com) [otelo.pons@hbxgroup.com](mailto:otelo.pons@hbxgroup.com) [Daniel ACOSTA](mailto:daniel.acosta@devoteam.com)
Archivos adjuntos [Roiback - Daily ](https://calendar.google.com/calendar/event?eid=NWt0bWI2aDJ0MDZiZmx2N21lNWhsZ2JnazJfMjAyNjA1MjZUMDczMDAwWiB1cmJhbm8ubGxhbWFzQGRldm90ZWFtLmNvbQ)
Registros de la reunión [Transcripción](https://docs.google.com/document/d/1vOQD3ARNdr_sSsd7jS1__NNLj9lGWYQTi9Xqkuv0NJ4/edit?usp=drive_web&tab=t.yvme89tlwq97) 


Resumen
La sesión consolidó la arquitectura de datos mediante la creación de un proyecto independiente de gobernanza.

Diseño y glosario técnico
Se validó la fase de diseño y la estructura del glosario con sus relaciones. Se priorizó la automatización para optimizar la conexión con el almacén de datos.

Arquitectura y datos web
Se definió la estructura de tablas de hechos y dimensiones incluyendo el mapeo de dominios de Google Analytics. Se determinó separar el motor de reservas del tráfico web.

Gobernanza de datos final
Se decidió crear un proyecto independiente para el catálogo y la gobernanza de datos. Esto permitirá gestionar permisos y mantener un entorno limpio para los usuarios.

Califica este resumen: Útil o Poco útil


Próximos pasos
[Ana Martín] Revisar Documento Discovery: Evaluar el contenido del documento para asegurar que no se omita información relevante.
[Otelo Pons] Revisar Diagramas: Analizar la estructura de los esquemas y la documentación técnica presentada.
[Otelo Pons] Otorgar Permisos: Conceder acceso a la tabla de mapeo de dominios de Google Analytics.
[El grupo] Validar Análisis: Revisar el estado de la fase de análisis y los esquemas durante la reunión de mañana.
[Otelo Pons, Ana Martín] Definir Ubicación Glosario: Determinar si el catálogo de términos se almacenará en un proyecto independiente o en el de producción.
[Otelo Pons] Revisar Indicadores: Verificar si los indicadores de rendimiento del motor de reservas ayudan a resolver el diagnóstico actual.
[Otelo Pons] Investigar temas: Investigar los puntos discutidos durante la sesión para poder tratarlos en la reunión de mañana.
[Belen Torres] Consultar disponibilidad: Preguntar en el chat por la disponibilidad del equipo para realizar una reunión durante la tarde.
[Ana Martín] Comentar slide: Añadir comentarios en el documento de diapositivas para definir el horario de la próxima reunión.


Detalles
Estado actual de la fase de diseño: Belen Torres confirma que la fase de diseño concluirá la próxima semana y que el equipo se encuentra actualmente en la etapa de análisis para proceder con la documentación (00:00:10). Se enfatiza la importancia de validar los diagramas y el documento de Discovery antes de cerrar esta fase, asegurando que no se omita información crítica proveniente del resumen ejecutivo (00:01:56).
Definición y estructura del glosario: Ana Martín presenta el estado actual del glosario, que incluye categorías de ventas y reservas, consultando sobre la gestión de términos de negocio y sus relaciones (00:02:51). Belen Torres aclara que es posible relacionar términos entre sí o con tablas y columnas en el catálogo, sugiriendo que la estructura se refine según sea necesario a medida que el equipo trabaje con la herramienta (00:05:18).
Automatización y mantenimiento del glosario: Se discute la necesidad de automatizar la conexión entre el almacén de datos (Data Warehouse) y el glosario para optimizar tiempos (00:07:57). Belen Torres sugiere que, dado que utilizan herramientas de transformación de datos, es posible crear descripciones de campos que aparezcan en BigQuery, aunque el flujo exacto de mantenimiento entre Datafit y el glosario aún debe definirse (00:09:00).
Uso de términos de negocio con el agente: Ana Martín y Jose Ortuño debaten sobre la utilidad de emplear el glosario para proporcionar contexto a los agentes, permitiendo que comprendan la relación entre los términos de negocio y los campos de datos durante la interacción. Se menciona la posibilidad de que el sistema solicite aclaraciones al usuario si la métrica solicitada es ambigua, como diferenciar entre precio medio por reserva o precio medio por habitación (00:10:03).
Problemas de acceso técnico y restricciones de software: Otelo Pons reporta dificultades para acceder a las herramientas de reunión debido a restricciones en los equipos con sistema operativo Windows de la empresa, que impiden el uso de Gmail (00:14:24). Jose Ortuño y Ana Martín comentan que en otros departamentos han solicitado computadoras Mac para evitar estas limitaciones técnicas y facilitar la instalación del software necesario (00:15:27).
Estructura de la tabla de hechos y dimensiones: Belen Torres presenta el diseño de la arquitectura de datos, proponiendo una tabla principal de hechos (Bookings) que incluye información sobre cancelaciones, fechas, indicadores clave de desempeño (KPIs) y claves subrogadas. Se incluye una tabla opcional de clientes y una prioridad en la tabla de alojamiento (Accommodation), que ayudará en el análisis de anomalías y segmentación, resolviendo diagnósticos previos (00:16:44).
Metodología de conteo y datos de Google Analytics: Existe una discusión sobre la precisión de los indicadores clave de desempeño de tráfico web; Otelo Pons y Ana Martín explican que el conteo actual se basa en usuarios y no solo en sesiones, debido a la complejidad de medir eventos en Google Analytics (00:21:59). Se aborda cómo la falta de consentimiento de cookies genera datos nulos y cómo esto impacta la medición de la tasa de conversión, que se calcula cruzando datos de reservas con datos de Google Analytics (00:22:50) (00:25:33).
Integración de tablas de mapeo de dominios: Otelo Pons explica la importancia de contar con una tabla específica de mapeo de dominios de Google Analytics para unificar registros, ya que un mismo sitio web puede aparecer con múltiples dominios debido a traducciones u otros factores (00:29:16). Se acuerda que Otelo Pons otorgará acceso a esta tabla de mapeo para mejorar la consistencia de los datos (00:30:29).
Ubicación del proyecto del glosario: Tras debatir si el glosario debería residir en el proyecto de producción o en uno independiente, Otelo Pons y el equipo deciden crear un proyecto independiente para el catálogo y la gobernanza de datos. Esta decisión se toma para mantener un entorno más limpio y facilitar la gestión de permisos para los usuarios de negocio que necesiten consultar la gobernanza (00:31:29).
Estrategia de datos del motor de reservas: Otelo Pons aclara que la separación de las tablas de motor de reservas y las de tráfico web es necesaria porque existen clientes que solo utilizan el motor. Además, el motor incluye cálculos específicos sobre disponibilidad y peticiones que no se aplican al resto de los eventos de la web, siendo información relevante para resolver diagnósticos de negocio (00:34:01).
Planificación de reuniones de seguimiento: Debido a que Otelo Pons debe retirarse, se acuerda continuar la discusión sobre los puntos técnicos pendientes mediante comunicación escrita y programar una nueva reunión para profundizar en el análisis de datos (00:36:22). Las personas participantes coordinarán su disponibilidad a través de herramientas de mensajería para finalizar la validación de la estructura base del proyecto (00:37:16).


Revisa las notas de Gemini para asegurarte de que sean precisas. Obtén sugerencias y descubre cómo Gemini toma notas
Cómo es la calidad de estas notas específicas? Responde una breve encuesta para darnos tu opinión; por ejemplo, cuán útiles te resultaron las notas.
