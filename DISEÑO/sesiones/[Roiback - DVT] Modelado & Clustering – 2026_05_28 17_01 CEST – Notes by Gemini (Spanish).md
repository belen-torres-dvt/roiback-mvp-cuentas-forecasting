may 28, 2026
[Roiback - DVT] Modelado & Clustering
Invitado [Jose Ortuño](mailto:jose.ortuno@devoteam.com) [Daniel ACOSTA](mailto:daniel.acosta@devoteam.com) [Juan Ezquerro](mailto:juan.ezquerro@devoteam.com) [Ana Martín](mailto:ana.martin@roiback.com) [Belen Torres](mailto:belen.torres@devoteam.com) [otelo.pons@hbxgroup.com](mailto:otelo.pons@hbxgroup.com) [Urbano Llamas](mailto:urbano.llamas@devoteam.com)
Archivos adjuntos [[Roiback - DVT] Modelado & Clustering](https://calendar.google.com/calendar/event?eid=MGozc3JzcHJlM3FmaHE2N2FxNzh2bm9wbmkgYmVsZW4udG9ycmVzQGRldm90ZWFtLmNvbQ)
Registros de la reunión [Transcripción](https://docs.google.com/document/d/1NsQERT4GnFTSPiqqM6KbmroyTCEaG4V42dEd1K1d3Fw/edit?usp=drive_web&tab=t.ka92jqr6oj31) [Notas de Gemini (Inglés)](https://docs.google.com/document/d/1T3qt8Oywc6IZtUmLN5WR8xMdb7t2AEtVZwop8mAN1vY/edit?usp=meet_tnfm_email) 


Resumen
La reunión definió la arquitectura de seguimiento de datos y priorizó modelos analíticos simples sobre configuraciones complejas.

Ajustes de seguimiento web
Se definió el uso de reservas para el cálculo de conversión y la consolidación de usuarios únicos mediante identificadores compartidos.

Estandarización de datos
Se normalizaron los mercados, dispositivos y fuentes de reserva para asegurar la coherencia en el cruce de información analítica.

Priorización del desarrollo
El equipo acordó implementar modelos estadísticos básicos antes de adoptar arquitecturas complejas de agrupamiento para optimizar el mantenimiento y escalabilidad.

Califica este resumen: Útil o Poco útil


Próximos pasos
[Belen Torres] Analizar Booking Source: Investigar los valores del Booking Source para identificar cuales corresponden a la web y confirmar la configuracion para el cruce de datos.
[Belen Torres] Revisar mapeo hoteles: Investigar la discrepancia en el mapeo de los codigos de hotel y presentar los hallazgos en la proxima reunion.
[Belen Torres] Compartir puntos chat: Anotar los puntos pendientes sobre la tasa de disponibilidad y el clustering en el chat. Preparar estos temas para discutirlos en la reunion de mañana.
[El grupo] Transformar datos dispositivo: Realizar la transformacion de los datos de dispositivos para estandarizar los valores entre Analytics y la tabla de reservas.
[The group] Definir manejo de datos: Definir el procedimiento a seguir para los casos en los que no se disponga de datos o solo se cuente con un dato.
[The group] Revisar analisis demandas: Revisar el análisis de demandas para discutirlo en la próxima sesión.
[Otelo Pons] Enviar requisitos proyecto: Enviar por correo electrónico los requisitos necesarios para configurar el nuevo proyecto.
[Daniel ACOSTA] Acceder GitLab: Intentar nuevamente acceder a la cuenta de GitLab mañana por la mañana y verificar la carpeta de spam.
[Daniel ACOSTA] Notificar estado acceso: Escribir un correo electrónico para informar sobre el estado del acceso a GitLab.
[Daniel ACOSTA] Enviar documentacion demostracion: Enviar la documentación y las instrucciones necesarias para dejar la demostración del proyecto lista.


Detalles
Cálculo de la tasa de conversión: Otelo Pons explica que, debido a la falta de aproximadamente el 30% de los eventos de compra por temas de consentimiento, han decidido utilizar los "bookings" (reservas reales) en lugar del evento "purchase" para calcular la conversión. La métrica acordada para este análisis consiste en dividir los usuarios entre las reservas (00:00:00).
Arquitectura de seguimiento web y motor: Se discute cómo distinguir entre el tráfico del motor de reservas y la web general. Se confirma que, aunque una propiedad pueda cambiar de dominio (por ejemplo, al pasar a un motor de reservas), el código de análisis es el mismo, y el equipo ya ha clasificado qué URLs y eventos pertenecen a cada categoría para separar las tablas de datos correctamente (00:02:52).
Consolidación de usuarios únicos: Para obtener la métrica de usuarios correctamente, el equipo agrupará por 'User ID' tanto en la tabla de tráfico web como en la de motor de reservas. Esto garantiza que un mismo usuario que navega por ambos entornos no sea contabilizado dos veces (00:06:28).
Limpieza de Booking Source: Belen Torres y Otelo Pons revisan los valores del campo 'Booking Source'. Se acuerda filtrar para asegurar que el tráfico provenga de la web y excluir otros tipos como agencias, utilizando el dominio para confirmar la procedencia de la reserva (00:07:52).
Normalización de dispositivos y mercados: Se identifica la necesidad de estandarizar los datos de dispositivos (ajustando minúsculas y mayúsculas entre las fuentes) y los mercados (mapeando correctamente países desde la IP) para lograr un cruce preciso de la información (00:11:36).
Identificación de hoteles y cadenas: Se debate el uso de 'Hotel Code' en lugar de 'Hotel ID' para identificar los hoteles, dado que el código se encuentra en los parámetros de la URL. Se reconoce que, debido a particularidades en los datos, a veces existen múltiples códigos para un mismo hotel, lo cual requiere una gestión cuidadosa mediante agregaciones (00:13:10).
Análisis de disponibilidad y demanda: Se define que el análisis de demanda se basará en el conteo de peticiones de disponibilidad y no en usuarios, ya que el objetivo principal es detectar problemas técnicos cuando no se ofrecen resultados de habitaciones (00:19:18).
Estrategia de clustering para detección de anomalías: Jose Ortuño propone integrar una tabla intermedia para clasificar hoteles en clusters. El objetivo es comparar las métricas de un hotel con el promedio de hoteles similares para identificar anomalías temporales. Otelo Pons expresa cautela sobre la complejidad añadida y sugiere comenzar con diseños más sencillos (00:21:51).
Priorización de modelos sencillos: Se acuerda priorizar la implementación de modelos básicos (enfocándose primero en reservas y TTV) antes de abordar arquitecturas complejas de clustering. El equipo decide ir iterando para ganar rendimiento antes de añadir capas de complejidad adicionales (00:23:36).
Escalabilidad y mantenimiento de modelos: Se debate si crear un modelo independiente por cada hotel o aplicar modelos generales. El consenso es evitar la creación masiva de submodelos individuales para reducir la carga de mantenimiento y los costes, utilizando el mismo algoritmo aplicado a diferentes conjuntos de datos siempre que sea posible (00:26:23).
Normalización de estacionalidad: Daniel ACOSTA y Otelo Pons proponen normalizar los datos (entre 0 y 1) y excluir el factor precio para agrupar hoteles por su comportamiento de volumen y estacionalidad. Esto permitiría aplicar grupos de algoritmos optimizados para diferentes perfiles de hoteles, como por ejemplo diferenciar entre zonas costeras y urbanas (00:32:03).
Enfoque de prototipado temprano: El equipo acuerda realizar pruebas tempranas utilizando exportaciones estáticas del histórico de reservas y TTV, sin esperar a completar la infraestructura total. Esto permitirá validar los modelos de forma ágil (00:35:31).
Uso del histórico de datos: Se toma la decisión de utilizar el histórico completo de datos disponible, reconociendo que los resultados necesitarán ser ajustados en la práctica, independientemente de lo que indique la teoría inicial (00:39:37).
Gestión de accesos y credenciales: Daniel ACOSTA y Otelo Pons tratan las dificultades técnicas para acceder a GitLab y acuerdan resolver el problema de las credenciales al día siguiente para avanzar con la configuración del proyecto (00:42:29).


Revisa las notas de Gemini para asegurarte de que sean precisas. Obtén sugerencias y descubre cómo Gemini toma notas
Cómo es la calidad de estas notas específicas? Responde una breve encuesta para darnos tu opinión; por ejemplo, cuán útiles te resultaron las notas.
