# Política de seguridad

> **Nota sobre la traducción (r4):** Esta traducción se ha elaborado con ayuda de la IA. Está pendiente de revisión por hablantes nativos y especialistas en los ámbitos pertinentes. El [texto original en inglés](SECURITY.md) prevalece. Esta traducción no está aprobada para su uso en operaciones humanitarias.

[Inicio](README.es.md) · [Inglés sencillo](SECURITY.simple.md)

**Versión:** 0.1  
**Estado:** Borrador inicial. Aún no se han establecido mecanismos para comunicar problemas de seguridad.

## Alcance
Esta política se refiere a los problemas de seguridad que afectan al código, los repositorios, los sitios web, las herramientas y los prototipos técnicos de IAH. No sustituye a los servicios de emergencia ni ofrece un canal para comunicar amenazas urgentes para la vida de las personas.

## Divulgación responsable
Por favor, no publiques contraseñas, tokens de acceso, claves privadas, datos personales ni instrucciones detalladas que permitan a otras personas aprovechar una vulnerabilidad.

Antes de que IAH invite al público a comunicar vulnerabilidades o se encargue del funcionamiento de sistemas que manejen información sensible, se debe establecer y probar una vía privada de comunicación. Hasta que figure aquí una vía supervisada, IAH no puede prometer que recibirá los informes de forma confidencial, confirmará su recepción, investigará lo comunicado o responderá en un plazo determinado.

Los debates públicos, las incidencias y los archivos del repositorio no son vías privadas de comunicación. No publiques allí detalles de vulnerabilidades ni información sensible.

No inventes ni des por supuesta una dirección de contacto. Cuando se haya establecido una dirección adecuada o un canal adecuado para comunicar problemas de seguridad, añade aquí ese medio de contacto y explica quién puede acceder a los informes y cómo se gestionarán.

## Qué incluir en un informe
Cuando se disponga de una vía de comunicación segura, un informe útil puede incluir:
- Una descripción concisa del problema y de su posible impacto.
- El repositorio, el componente o la versión afectados.
- Pasos para reproducir el problema sin acceder a datos de otras personas ni modificarlos ni exponerlos.
- Cualquier limitación o factor atenuante conocido.

No hagas pruebas con sistemas o datos sin autorización. Evita las acciones que puedan interrumpir servicios, destruir datos, invadir la privacidad o poner a las personas en riesgo.

## Principios de respuesta y corrección
En la medida en que su capacidad lo permita, IAH debería evaluar los problemas comunicados según su gravedad y el daño potencial, restringir el acceso a los informes, evitar la recopilación innecesaria de información sobre quienes los presentan, documentar las decisiones y comunicar las medidas correctivas u otros resultados cuando sea seguro hacerlo.

Si una vulnerabilidad grave genera un riesgo inaceptable y no se dispone de medidas adecuadas para mitigarlo, IAH debe suspender temporalmente la función afectada, restringirla o desconectarla. La divulgación pública debería coordinarse teniendo en cuenta la seguridad y no debería exponer a las personas a daños adicionales.

## Limitaciones actuales
IAH se encuentra en una etapa temprana de desarrollo. Su trabajo actual se centra en la documentación y la investigación. Actualmente no cuenta con un equipo dedicado a la seguridad, un canal supervisado para comunicar vulnerabilidades, un servicio de respuesta a incidentes ni plazos de respuesta garantizados. No deben llevarse a cabo trabajos para los que IAH no pueda proporcionar las medidas de protección requeridas o no pueda proporcionar los mecanismos de respuesta a incidentes necesarios. Los sistemas que manejen información sensible, desempeñen funciones esenciales para la protección frente a amenazas o para la prevención de daños, o por otros motivos sean de alto riesgo no deben ponerse en funcionamiento hasta que se disponga de mecanismos adecuados de seguridad y gestión de incidentes.

Consulta el [Marco de gobernanza](GOVERNANCE.es.md) para conocer los requisitos más amplios de salvaguarda y gestión de riesgos, y la [presentación del proyecto](README.es.md) para conocer los mecanismos actuales de participación.
