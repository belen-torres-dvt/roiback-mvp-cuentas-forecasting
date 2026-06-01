may 21, 2026
Roiback - MVP Cuentas y forecasting - Semanal 
Invitado [Jose Ortuño](mailto:jose.ortuno@devoteam.com) [Daniel ACOSTA](mailto:daniel.acosta@devoteam.com) [Juan Ezquerro](mailto:juan.ezquerro@devoteam.com) [Ana Martín](mailto:ana.martin@roiback.com) [Urbano Llamas](mailto:urbano.llamas@devoteam.com) [cc: Belen Torres](mailto:belen.torres@devoteam.com) [Otelo Pons Alonso](mailto:otelo.pons@hbxgroup.com)
Archivos adjuntos [Roiback - MVP Cuentas y forecasting - Semanal ](https://calendar.google.com/calendar/event?eid=MThxMXRybmNlam9icW84Nmo4YWlyN2ZjOWdfMjAyNjA1MjFUMDczMDAwWiB1cmJhbm8ubGxhbWFzQGRldm90ZWFtLmNvbQ)


Resumen
La sesión estableció plazos de diseño, abordó obstáculos de acceso a datos y definió estrategias de modelado.

Estado y diseño proyecto
La fase de diseño se completará en 2 semanas. El equipo integra requisitos técnicos y funcionales en Jira.

Arquitectura y acceso datos
La falta de acceso a tablas core se gestiona mediante trabajo provisional. Se prioriza el modelado de arquitectura y gobernanza ML.

Modelado y estrategia técnica
El modelo de clustering integrará estacionalidad y ventas ante la falta de datos descriptivos. Se optó por un enfoque de modelado progresivo.

Califica este resumen: Útil o Poco útil


Próximos pasos
[Business Intelligence] Resolver acceso dataset: Resolver los problemas de acceso al dataset de core para que el equipo pueda consultar las tablas de cuentas y propiedades.
[Business Intelligence] Revisar diseño: Revisar el documento de diseño y diagramas de forma completa y enviar comentarios al equipo.
[Belen Torres] Enviar dudas: Recopilar y enviar la lista de preguntas pendientes al equipo para discutirlas en la próxima sesión.


Detalles
Estado del proyecto y cronograma: Urbano Llamas da inicio a la reunión informando sobre el estado actual del cronograma del proyecto. Se comunica que, al estar comenzando la semana cinco, el objetivo principal es finalizar la fase de diseño, incluyendo el descubrimiento y el diseño técnico, en las próximas dos semanas. Urbano Llamas aclara que se proporcionará una visión más granular de las etapas en las próximas diapositivas, manteniendo la estructura de seguimiento a través de la herramienta Jira.
Fase de Discovery y entregables: Belen Torres informa que la fase de descubrimiento se ha completado, incluyendo los documentos con el inventario de recursos de la arquitectura actual (ASIS), objetivos estratégicos, requisitos técnicos y funcionales, además del análisis de los puntos críticos (pain points) y recomendaciones. Se comunica que el documento de Discovery está disponible para su revisión y se invita al equipo a realizar preguntas si surgen dudas.
Planificación de la fase de diseño: Belen Torres detalla que la fase de diseño, iniciada la semana anterior, cuenta con un plazo de dos semanas para su finalización. El plan incluye completar el análisis para la semana cinco y, para la semana seis, entregar el documento de diseño, el inventario de tablas y el plan de pruebas. Se enfatiza que, aunque es un plan estructurado, los documentos son flexibles y pueden actualizarse si surgen nuevas necesidades técnicas durante el proceso.
Arquitectura de ML y gobernanza de datos: Jose Ortuño y Belen Torres discuten la necesidad de detallar los diagramas de arquitectura para el aprendizaje automático (ML), enfocándose en servicios, gobernanza de datos, seguridad e infraestructura. Belen Torres resalta la importancia de modelar queries específicas para los modelos de clustering y anomalías para asegurar que la implementación técnica se alinee con los objetivos del proyecto.
Acceso a datos de Core: Belen Torres señala un inconveniente técnico donde el equipo no puede acceder a las tablas del dataset de core, específicamente en lo relativo a accounts y properties. Business Intelligence reconoce el problema y acuerda gestionarlo para restablecer el acceso, mientras se continúa trabajando en el modelado de la capa gold de manera provisional.
Características para el modelo de clustering: Jose Ortuño y Business Intelligence debaten sobre las variables a incluir en el modelo de clustering. Jose Ortuño menciona la falta de información directa sobre características descriptivas de los hoteles (como piscina, tamaño de habitaciones o servicios de bienestar). Se acuerda que, en lugar de depender únicamente de características intrínsecas, el modelo se centrará en datos operativos como la estacionalidad, el comportamiento de ventas y el precio promedio de las habitaciones.
Análisis de estacionalidad y ubicación: Daniel ACOSTA ilustra cómo factores geográficos y estacionales, como el clima en Cádiz frente a Tenerife o eventos específicos, influyen fuertemente en el comportamiento de los hoteles. Business Intelligence reafirma que, dado que no siempre se dispone de datos de zona o características detalladas, se debe priorizar el análisis de la estacionalidad y el comportamiento histórico de las ventas para la segmentación.
Estrategia técnica de modelado: Daniel ACOSTA y Business Intelligence discuten sobre el uso de modelos automáticos como TimesFM frente a métodos clásicos como ARIMA con variables exógenas. Daniel ACOSTA sugiere que TimesFM es útil para una aproximación rápida, pero que para entender la relación entre precio y ocupación, se requieren modelos más robustos que consideren la demanda histórica. Se acuerda mantener un enfoque progresivo, empezando por implementaciones básicas para validar la calidad de los resultados.
Impacto de factores externos: Ana Martín y Daniel ACOSTA analizan cómo eventos externos (festivales, conciertos o vacaciones escolares) generan picos de demanda que alteran los patrones históricos de los hoteles. Se propone integrar el análisis del tráfico de búsquedas y la estacionalidad de mercado en el modelo para interpretar mejor las variaciones en los datos, en lugar de confiar únicamente en el histórico de largo plazo.
Próximos pasos y seguimiento: Urbano Llamas confirma que se mantendrá la reunión diaria (daily) programada para el día siguiente para resolver dudas pendientes. Belen Torres se compromete a recopilar y enviar sus preguntas por el chat, mientras que Business Intelligence indica que revisará el proceso de diseño desde casa para ofrecer feedback adicional.


Revisa las notas de Gemini para asegurarte de que sean precisas. Obtén sugerencias y descubre cómo Gemini toma notas
Cómo es la calidad de estas notas específicas? Responde una breve encuesta para darnos tu opinión; por ejemplo, cuán útiles te resultaron las notas.
