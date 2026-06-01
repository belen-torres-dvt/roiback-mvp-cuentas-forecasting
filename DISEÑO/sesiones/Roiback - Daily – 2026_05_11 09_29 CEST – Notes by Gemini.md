may 11, 2026
Roiback - Daily 
Invitado [Jose Ortuño](mailto:jose.ortuno@devoteam.com) [Daniel ACOSTA](mailto:daniel.acosta@devoteam.com) [Ana Martín](mailto:ana.martin@roiback.com) [Urbano Llamas](mailto:urbano.llamas@devoteam.com) [Belen Torres](mailto:belen.torres@devoteam.com) [Otelo Pons Alonso](mailto:otelo.pons@hbxgroup.com) [Juan Ezquerro](mailto:juan.ezquerro@devoteam.com)
Archivos adjuntos [Roiback - Daily ](https://calendar.google.com/calendar/event?eid=NW8wYWprNWtqc3FqZGE5YmlzazUwNGF1MWJfMjAyNjA1MTFUMDczMDAwWiB1cmJhbm8ubGxhbWFzQGRldm90ZWFtLmNvbQ)
Registros de la reunión [Transcripción](https://docs.google.com/document/d/1JxvVcr-JnevlTM4QYLStPZZqyLDCYiu5elOZfhoMu9w/edit?usp=drive_web&tab=t.rwrrqk7u3hgu) 


Resumen
Revisión sobre arquitectura de datos analíticos y consolidación técnica para optimizar flujos de trabajo e integridad.

Arquitectura y gobernanza técnica
Se discutió la necesidad de profesionalizar la estructura actual, que carece de gobernanza y genera datasets dispersos. El equipo evaluará consolidar fuentes existentes para evitar duplicidad técnica.

Decisión sobre transferencia datos
Se acordó analizar la viabilidad de utilizar la tabla de eventos consolidada como fuente primaria, descartando nuevas transferencias desde la plataforma de Analytics.

Optimización y acceso datos
Se otorgarán permisos de acceso para auditoría técnica. El enfoque priorizará filtrar volúmenes masivos de datos irrelevantes para optimizar el rendimiento del modelo en BigQuery.

Califica este resumen: Útil o Poco útil


Próximos pasos
[Otelo Pons] Otorgar Permisos: Otorgar permisos Data Viewer y Job User sobre datasets CRS y CGS. Proporcionar acceso directo a tabla grande unificada de Analytics.
[Otelo Pons] Revisar Lógica Analytics: Revisar lógica de creación para tabla grande unificada de Analytics. Determinar si equipo debe replicar o usar tabla existente.
[Urbano Llamas] Enviar Correo Reunión: Enviar correo con 2 slots de 45 minutos para reunión sobre otro proyecto.
[Otelo Pons] Seleccionar Propiedades: Marcar 2 o 3 propiedades interesantes que utilicen sistema.
[Otelo Pons] Obtener Listado Propiedades: Sacar listado de propiedades de Analytics que utilizan actualmente.
[Otelo Pons] Identificar Campos Excluidos: Identificar campos de la tabla Bookings que no serán necesarios. Excluir información sensible como email de cliente.


Detalles
Estructura de datos en Analytics: Belen Torres consultó sobre la lógica de añadir un dataset por propiedad y si esto era una decisión estratégica o técnica. Otelo Pons aclaró que la tabla de eventos es la fuente primaria para el equipo y que, si bien la estructura actual se generó según las peticiones de los usuarios, el objetivo es consolidar y ordenar estos procesos que actualmente no están gobernados (00:00:01).
Gestión de datos históricos y procesos: Belen Torres señaló que los datos no son incrementales y que las tablas se sobrescriben sin un histórico evidente en la estructura actual. Otelo Pons confirmó este funcionamiento, explicando que se crean tablas diarias y que, aunque el volumen de eventos varía entre 7 y 900 registros por tabla según la propiedad, la intención es profesionalizar el procesamiento de estos datos (00:01:14).
Impacto en el flujo de trabajo: Belen Torres advirtió que leer cada uno de los datasets mediante un bucle en el nuevo proyecto aumentará la complejidad, aunque admitió que es viable técnicamente. Otelo Pons expresó su deseo de ordenar la arquitectura actual, la cual depende de funciones sin gobernanza, para mejorar la integridad de los datos (00:02:28).
Inventario y mapeo de propiedades: Otelo Pons presentó la tabla "GA4 accounts", la cual relaciona cada dataset con las propiedades y dominios correspondientes, permitiendo cruzar información con otros sistemas como los datos de reservas. Daniel ACOSTA consultó sobre el mantenimiento de este inventario, confirmando Otelo Pons que se gestiona mediante un archivo Excel automatizado por Pascual (00:03:42).
Arquitectura Medallion y modelado: Belen Torres sugirió aplicar una arquitectura "Medallion" para el modelado de datos en la capa "Gold", enfocándose en las tablas de propiedades, informes de eventos y la tabla "OneB". Otelo Pons aclaró que la tabla "OneB" se alimenta de los datos de Analytics, diferenciándose claramente de los datos de reservas del motor de reservas (00:07:10).
Decisión sobre transferencia de datos: Otelo Pons explicó que utilizan un bucle para consolidar eventos del motor de reservas y eventos externos en una única tabla. Se acordó que el equipo analizará la viabilidad de utilizar esta tabla ya existente como fuente primaria en lugar de crear una nueva transferencia desde la plataforma de Analytics a BigQuery (00:09:10).
Uso de métricas y alarmas: Otelo Pons especificó que la información de Analytics se utiliza principalmente para monitorear caídas de tráfico. El resto de los indicadores clave de rendimiento (KPIs) y alarmas de negocio se derivan directamente de la tabla de reservas, la cual consideran el núcleo del proyecto (00:11:16).
Desafíos en la atribución de tráfico: Ana Martín y Daniel ACOSTA discutieron la complejidad de atribuir tráfico en propiedades con múltiples hoteles, especialmente cuando el dominio web es compartido para toda la cadena. Se concluyó que el tráfico al motor de reservas es más fácil de imputar a un hotel específico que el tráfico a la página web general, donde la visibilidad es a nivel de marca (00:12:37).
Plan de enriquecimiento de datos con web scraping: Daniel ACOSTA compartió que, para resolver la falta de detalle en las características de los hoteles, planea realizar "scraping" de las páginas web para estructurar datos en BigQuery. El objetivo es identificar características de los hoteles por ciudad y país, evitando mezclar información de ubicaciones dispares (00:16:07).
Solicitud de permisos de acceso: Belen Torres solicitó acceso a los datasets y tablas necesarias para realizar la auditoría. Otelo Pons acordó proporcionar los permisos de "Metadata Viewer" y "Job User" en el proyecto de "Booking Playground" y otros entornos relevantes para que el equipo pueda ejecutar consultas (00:17:09).
Clarificación del alcance del análisis: Belen Torres enfatizó que el objetivo es entender la lógica actual para decidir si replicar el proceso o consumir los datos ya transformados. Otelo Pons se comprometió a revisar si puede proporcionar la lógica de transformación de la tabla grande o si es preferible el acceso directo a los datos, dado que las transformaciones son complejas y dependen de múltiples factores (00:20:26).
Coordinación de reuniones y gestión de agenda: Urbano Llamas, Ana Martín, Daniel ACOSTA y Otelo Pons coordinaron cambios en las reuniones recurrentes para la semana del 12 y 19 de septiembre, resolviendo confusiones sobre los horarios de las sesiones de 9:30 a 10:30 (00:24:54) (00:27:56).
Detalle de fuentes de datos de Salesforce y reservas: Otelo Pons explicó la estructura de las tablas provenientes de Salesforce y del motor de reservas CRS/CGS. Destacó el uso de "Chain ID" y "Hotel ID" para relacionar cadenas y establecimientos, además de la inclusión de campos como zona horaria, latitud y longitud para facilitar las conversiones de fecha y transformaciones geográficas (00:28:36).
Limitaciones de volumen y filtros de datos: Belen Torres planteó preocupaciones sobre el volumen de datos (posibles terabytes) y la necesidad de filtrar información innecesaria. Otelo Pons aclaró que no se utilizan todas las propiedades y se comprometió a ayudar a identificar qué campos son irrelevantes (como pagos o detalles excesivos de habitaciones) para optimizar el modelo (00:32:33) (00:41:09).
Desafíos regionales en los datos: Se abordó cómo las distintas regiones (APAC, LATAM, etc.) afectan la consolidación de datos debido a las zonas horarias y los cortes de carga. Otelo Pons y Daniel ACOSTA discutieron la necesidad de normalizar estas diferencias para asegurar que el sistema de alertas sea preciso en tiempo real (00:52:31).


Revisa las notas de Gemini para asegurarte de que sean precisas. Obtén sugerencias y descubre cómo Gemini toma notas
Cómo es la calidad de estas notas específicas? Responde una breve encuesta para darnos tu opinión; por ejemplo, cuán útiles te resultaron las notas.
