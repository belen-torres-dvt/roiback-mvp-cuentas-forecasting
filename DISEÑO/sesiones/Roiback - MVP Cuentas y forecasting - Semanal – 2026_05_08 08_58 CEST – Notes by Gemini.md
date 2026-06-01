may 8, 2026
Roiback - MVP Cuentas y forecasting - Semanal 
Invitado [Jose Ortuño](mailto:jose.ortuno@devoteam.com) [Daniel ACOSTA](mailto:daniel.acosta@devoteam.com) [Juan Ezquerro](mailto:juan.ezquerro@devoteam.com) [Ana Martín](mailto:ana.martin@roiback.com) [Urbano Llamas](mailto:urbano.llamas@devoteam.com) [cc: Belen Torres](mailto:belen.torres@devoteam.com) [Otelo Pons Alonso](mailto:otelo.pons@hbxgroup.com)
Archivos adjuntos [Roiback - MVP Cuentas y forecasting - Semanal ](https://calendar.google.com/calendar/event?eid=MThxMXRybmNlam9icW84Nmo4YWlyN2ZjOWdfMjAyNjA1MDdUMDczMDAwWiB1cmJhbm8ubGxhbWFzQGRldm90ZWFtLmNvbQ)
Registros de la reunión [Grabación](https://drive.google.com/file/d/1yjwF6OKwGDRb8Ll-kLHd35CkWhQXT5K5/view?usp=drive_web) 


Resumen
Sesión de planeación estratégica para formalizar acuerdos de confidencialidad y definir procesos de arquitectura de datos.

Logística y acuerdos legales
La firma del acuerdo de confidencialidad permite iniciar el acceso a datos técnicos. Se formalizó la frecuencia de sesiones de diseño y la metodología de documentación.

Estado del proyecto Discovery
El proyecto continúa tras retrasos, priorizando la reducción de esfuerzos manuales y el gobierno de datos. Se establecieron alertas tempranas y dashboards como casos prioritarios.

Arquitectura y permisos técnicos
Se debatió el acceso a BigQuery evitando la duplicación de datos mediante permisos de lectura. Se gestionarán los accesos a Google Analytics 4 mediante muestras representativas.

Califica este resumen: Útil o Poco útil


Próximos pasos
[Belen Torres] Definir Permisos: Enviar correo detallando roles/permisos específicos necesarios para Otelo.
[Otelo Pons] Preparar Documentación: Elaborar documentación específica para las fuentes de datos.
[Urbano Llamas] Agendar Reuniones: Programar reuniones diarias recurrentes para la fase de diseño. Lunes deben comenzar a las 9:30 AM; otros días a las 9 AM.
[Otelo Pons] Revisar Fuentes: Presentar los datos/tablas fuente detalladas durante la sesión del lunes.
[Belen Torres] Completar Diseño: Finalizar las pestañas/secciones pendientes del documento de diseño.
[Jose Ortuño] Finalizar Preguntas: Terminar las preguntas del modelo para el documento de diseño.
[Otelo Pons] Configurar Entorno: Crear proyecto de desarrollo/pruebas para el equipo. Copiar una cuenta de Analytics y la tabla Bookings completa.
[Urbano Llamas] Compartir Documento: Subir las diapositivas de presentación de Discovery a SharePoint.


Detalles
Sesión de apertura y logística del calendario: Urbano Llamas y Ana Martín confirmaron la coordinación de la reunión a través de Google Meet para evitar conflictos de agenda y bloqueos de calendario innecesarios. Urbano Llamas informó que Dani no pudo asistir por motivos de viaje. Se propuso formalizar un resumen del estado del proyecto cada dos semanas (cierre de sprint) para clarificar el progreso y los siguientes pasos, aunque se acordó aumentar la frecuencia de las sesiones de diseño de manera inmediata.
Estado de la firma del Acuerdo de Confidencialidad (NDA): Ana Martín confirmó que el NDA ya ha sido firmado por parte de Royback. Urbano Llamas señaló que la falta de este documento había bloqueado parcialmente la fase de Discovery, específicamente en lo referente al entendimiento técnico de los datos reales más allá del conocimiento del negocio. Con la firma completada, se acordó que la gestión de permisos para el equipo técnico se realizaría de forma inmediata.
Metodología de documentación y transcripción: Urbano Llamas explicó que utilizará las notas generadas por Gemini para el seguimiento de las reuniones, ofreciendo también la grabación de las sesiones si el equipo lo considera necesario para mayor detalle. Belen Torres mencionó dificultades técnicas para activar la transcripción en tiempo real, por lo que se acordó que Urbano Llamas resumirá las notas de Gemini como actas formales cuando sea necesario compartirlas con el cliente.
Fase de Discovery - Avances y entregables pendientes: Urbano Llamas indicó que, aunque teóricamente hoy finaliza la fase de Discovery, existen puntos por completar debido al retraso con los datos. Belen Torres detalló que los entregables principales son el documento de Discovery (que aborda objetivos, dolores y requisitos) y un inventario de la arquitectura "As-Is". El documento de Discovery se entregará formalmente una vez que se complete la auditoría de los conjuntos de datos (datasets) en la capa Raw de Royback.
Objetivos estratégicos y casos de uso prioritarios: Belen Torres resumió los objetivos principales, destacando la reducción del esfuerzo manual en diagnósticos, la implementación de un gobierno de datos integrado con Google Dataplex, la creación de métricas comunes y la gestión proactiva de alertas para detectar anomalías antes de que afecten los reportes reactivos. Como casos de uso de alta prioridad se identificaron el sistema de alertas tempranas y un cuadro de mando (dashboard) integral para reuniones con clientes, dejando la analítica conversacional (chatbot) como una prioridad media.
Puntos de dolor y fortalezas identificadas: El equipo detectó que la operatividad actual es reactiva y que la información está dispersa entre múltiples herramientas y usuarios, lo que genera conceptos divergentes sobre los mismos datos (como porcentajes de métricas específicas). Como fortalezas, Belen Torres resaltó que muchas fuentes de datos ya tienen integración directa con BigQuery y elogió la proactividad de Royback al preparar 11 diagnósticos y análisis que agilizarán el entendimiento técnico.
Recomendaciones para el diseño e implementación: Belen Torres recomendó centralizar el modelo de datos, utilizar Looker Studio para reportes unificados que consuman del Data Warehouse, desplegar alertas predictivas y automatizar el "framework" de trabajo para ahorrar tiempo en procesos manuales. También se sugirió implementar procesos de calidad de datos dentro de Google Cloud y automatizar la orquestación de los procesos de extracción, carga y transformación (ELT).
Planificación de la Fase de Diseño y sesiones recurrentes: A pesar de no haber terminado la auditoría de datos, Belen Torres propuso iniciar la fase de diseño la próxima semana con sesiones de gobernanza, infraestructura e inteligencia artificial. Se acordó establecer reuniones diarias de 30 a 40 minutos a las 09:00 (excepto los lunes a las 09:30 por logística personal de Ana Martín). El calendario de la próxima semana se verá afectado por la festividad de San Isidro el 15 de mayo y ausencias parciales de Belen Torres y Ana Martín, por lo que se grabarán las sesiones de infraestructura e IA para que Belen Torres pueda ponerse al día.
Protocolo de acceso y permisos de BigQuery: Otelo Pons propuso otorgar acceso a las tablas tal cual están en Royback para que funcionen como la capa "Raw" del proyecto. Surgió un debate técnico sobre si duplicar los datos: Otelo Pons prefiere crear un proyecto aparte ("playground") para evitar que usuarios externos accedan a producción, especialmente para las tablas de reservas (bookings) que tienen unos 9 millones de registros. Jose Ortuño y Belen Torres sugirieron que bastaría con permisos de lectura (`BigQuery Data Viewer` y `BigQuery Job User`) para realizar consultas desde su propio proyecto sin necesidad de duplicar volúmenes masivos de datos.
Acceso a datos de Google Analytics (GA4): Otelo Pons explicó la complejidad de los datos de GA4, que cuentan con 500 cuentas y datasets independientes, lo que hace imposible una copia total por el volumen de información. Se acordó que el lunes Otelo Pons mostrará la estructura de estas tablas y decidirán si se otorga acceso de consulta al proyecto completo o si se hace un "snapshot" de una cuenta representativa para realizar pruebas iniciales. Otelo Pons intentará gestionar estos accesos durante la tarde del viernes o a lo largo del día.


Revisa las notas de Gemini para asegurarte de que sean precisas. Obtén sugerencias y descubre cómo Gemini toma notas
Cómo es la calidad de estas notas específicas? Responde una breve encuesta para darnos tu opinión; por ejemplo, cuán útiles te resultaron las notas.
