may 20, 2026
Roiback - Daily 
Invitado [Jose Ortuño](mailto:jose.ortuno@devoteam.com) [Daniel ACOSTA](mailto:daniel.acosta@devoteam.com) [Ana Martín](mailto:ana.martin@roiback.com) [Urbano Llamas](mailto:urbano.llamas@devoteam.com) [Belen Torres](mailto:belen.torres@devoteam.com) [otelo.pons@hbxgroup.com](mailto:otelo.pons@hbxgroup.com) [Juan Ezquerro](mailto:juan.ezquerro@devoteam.com)
Archivos adjuntos [Roiback - Daily ](https://calendar.google.com/calendar/event?eid=NWt0bWI2aDJ0MDZiZmx2N21lNWhsZ2JnazJfMjAyNjA1MjBUMDczMDAwWiB1cmJhbm8ubGxhbWFzQGRldm90ZWFtLmNvbQ)
Registros de la reunión [Transcripción](https://docs.google.com/document/d/16HQ6wXaNZjskoUbHpWFby86mrvrQlhgNB2x_-17xeUw/edit?usp=drive_web&tab=t.gx8el2yxuyrq) 


Resumen
La reunión definió la arquitectura de datos con Google Cloud Platform y estandarizó procesos técnicos y gobernanza.

Arquitectura y diseño técnico
El equipo priorizó el diseño de la arquitectura para Google Cloud Platform utilizando un proyecto de desarrollo exclusivo. Se decidió integrar Dataflow para la transformación de datos y estructurar el modelo mediante capas de plata y oro.

Gobernanza y estándares modelo
Se estableció el uso exclusivo del inglés para la nomenclatura de tablas y campos. El equipo definió formalmente los roles de propietario y administrador de datos para gestionar la documentación técnica.

Visualización y estrategia futura
Se planea escalar la herramienta de análisis conversacional integrando BigQuery y sistemas de alertas. El equipo evaluará la viabilidad de la integración con Data Studio mediante una demostración interna.

Califica este resumen: Útil o Poco útil


Próximos pasos
[Belen Torres] Compartir diagramas: Exportar y compartir los diagramas de arquitectura y modelos de datos mediante Slack. Facilitar el acceso al equipo para su revisión y comentarios.
[Belen Torres] Revisar dimensiones: Revisar la estructura de la tabla de dimensiones de canales. Ajustar la lógica del diseño según las recomendaciones recibidas durante la sesión.
[El grupo] Planificar vacaciones: Coordinar y registrar las fechas de vacaciones del equipo para el verano. Garantizar la disponibilidad y organización interna del proyecto.
[Ana Martín] Comentar plantilla: Revisar y proporcionar comentarios sobre la estructura de la plantilla de DataPlex compartida. Validar los campos y categorías definidos.
[Ana Martín, Otelo Pons] Revisar Documentos: Revisar el documento de Discovery y el inventario subidos a SharePoint. Si existen dudas, comunicarlas a Belen Torres.
[Belen Torres] Analizar Capa Gold: Investigar la capa Gold para asegurar la selección correcta de campos y desglosar la tabla de dimensiones para evitar generalizaciones.
[Belen Torres] Finalizar Diagramas: Completar los diagramas de Knowledge Catalog y Dataflow.
[Belen Torres] Enviar Link: Mandar el enlace de acceso para probar la funcionalidad implementada.
[Belen Torres] Definir Cronograma: Analizar los plazos con el equipo y enviar un correo electrónico con los próximos pasos.
[Daniel ACOSTA, Belen Torres] Preparar Demo: Organizar una demostración sobre un dashboard potente desarrollado anteriormente para mostrar posibilidades de visualización.
[Ana Martín] Mostrar Herramienta: Coordinar una reunión para presentar el portal interno actual a Daniel ACOSTA y Belen Torres.


Detalles
Introducción y logística de la sesión: La reunión comenzó con saludos entre Urbano Llamas, Belen Torres, Otelo Pons y Ana Martín, durante los cuales se realizaron ajustes técnicos para mejorar la calidad del audio de Otelo Pons, quien informó sobre cambios constantes de herramientas como Slack, Teams y el sistema de reuniones. Se estableció que, aunque la comunicación técnica continuaría en la sesión, se buscaba definir con claridad el modelo de datos y la arquitectura (00:00:10) (00:04:03).
Coordinación de periodos de descanso: Urbano Llamas propuso gestionar la visibilidad de las vacaciones del equipo para organizar el trabajo entre Belen Torres, Chema (Jose Ortuño) y el resto del personal, considerando que la carga de trabajo no disminuye necesariamente en verano (00:01:48). Se concluyó que el equipo planea tomar al menos dos semanas en verano, adaptándose a la disponibilidad de los proyectos (00:03:11).
Objetivos de la sesión de diseño: Urbano Llamas explicó que la reunión se centraría en el diseño de arquitectura de los servicios de Google Cloud Platform y en el modelo de datos, dado que se encuentran en la fase de diseño posterior al descubrimiento. Se acordó que, si no se finalizaba la discusión sobre datos en el tiempo asignado, el equipo continuaría trabajando de forma autónoma o extendería la reunión semanal del día siguiente según lo necesario (00:04:52).
Resumen de la fase de diseño: Belen Torres detalló que el equipo se encuentra en la fase de diseño, creando documentación previa a la implementación para asegurar una meta de construcción clara. Se planea utilizar diagramas como base para el documento de diseño técnico, priorizando la arquitectura y el modelado de la capa Gold para facilitar la detección de anomalías (00:06:05).
Selección de fuentes de datos y entorno: Belen Torres expuso que, tras analizar los permisos, el equipo decidió utilizar directamente el conjunto de datos de Google Analytics existente en el proyecto, evitando duplicar tablas de gran tamaño (muchos teras) para no bloquear el modelo (00:07:30). Se determinó utilizar un proyecto nuevo de desarrollo para pruebas y construcción, con una estructura de producción similar, manteniendo la flexibilidad para añadir entornos intermedios si fuera necesario (00:08:47).
Estrategia de transformación y orquestación de datos: El proceso de transformación utilizará Dataflow, estructurado en capas de plata (limpieza), oro (modelado) y potencialmente platino si se requiere especificidad adicional (00:08:47). Para la orquestación, se propuso utilizar un programador en Dataflow, aunque se discutió la posibilidad de automatizar el proceso mediante un mensaje directo desde los procesos internos, permitiendo una ejecución dinámica (00:10:02).
Implementación de aprendizaje automático: Jose Ortuño explicó que se utilizará la capa de oro o platino como fuente para el modelo, implementando algoritmos de promedio móvil integrado autorregresivo (ARIMA) para series temporales y k-means para la agrupación de hoteles. Se prevé desplegar un agente de analítica en BigQuery con interfaces para el usuario a través de BigQuery, Data Studio y un backend en Cloud Run para el envío de alertas prioritarias por Slack (00:11:16) (00:22:39).
Monitoreo y gobernanza de datos: Se utilizará Cloud Monitoring para alertas de errores en el código, reglas de calidad y procesos. Belen Torres mencionó la integración de Dataplex para la gobernanza de datos, aunque se acordó actualizar los nombres de los servicios según los cambios recientes de la plataforma (00:12:58).
Modelado de dimensiones y tablas de hechos: Se presentó una estructura preliminar compuesta por cuatro tablas de dimensiones (alojamiento, calendario, geografía y segmento de canal) y tablas de hechos (reservas y tráfico/motor de reservas) (00:14:17). Belen Torres solicitó consejo sobre si mantener las tablas de Google Analytics separadas o unificarlas, enfatizando que el diseño es un borrador sujeto a ajustes según las necesidades técnicas de Jose Ortuño (00:15:30).
Acceso y colaboración en los diagramas: Surgieron dificultades para compartir los diagramas creados en Lucidchart debido a restricciones de acceso y costos de suscripción. Daniel ACOSTA sugerir compartir un enlace privado para usuarios logueados, mientras que Belen Torres se comprometió a intentar esta solución o, en su defecto, exportar los diagramas a un formato accesible para todos (00:18:24).
Gobernanza de nombres y nomenclatura: Se decidió estandarizar todos los nombres de tablas y campos en inglés para mantener la consistencia técnica, a pesar de que la documentación del glosario pueda mantenerse en español (00:20:25). Se aclaró que el "Data Owner" es la persona de negocio que solicita y valida el dato, mientras que el "Data Steward" es el perfil técnico encargado de su implementación (00:27:06).
Estrategia de visualización y herramientas futuras: Ana Martín consultó sobre la integración con las herramientas actuales de la empresa. Daniel ACOSTA y Belen Torres propusieron realizar una demostración (demo) de un dashboard avanzado desarrollado previamente para mostrar las capacidades de visualización e interacción que se buscan implementar (00:48:03) (00:51:42). Se acordó coordinar una sesión para presentar el portal interno de Royback y alinear expectativas tecnológicas (00:52:40).


Revisa las notas de Gemini para asegurarte de que sean precisas. Obtén sugerencias y descubre cómo Gemini toma notas
Cómo es la calidad de estas notas específicas? Responde una breve encuesta para darnos tu opinión; por ejemplo, cuán útiles te resultaron las notas.
