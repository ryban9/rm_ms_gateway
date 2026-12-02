# API OpenAPI para Angular

La URL base de las operaciones es http://localhost:8080.

Inicia discovery-server, los microservicios y api-gateway-service. Abre http://localhost:8080/swagger-ui.html y selecciona el servicio en la lista de contratos. El Gateway obtiene cada contrato desde Eureka.

En Authorize introduce el JWT de acceso de Supabase sin anteponer Bearer. Swagger añade Authorization automáticamente. En cada operación introduce X-Negocio-Codigo, por ejemplo RMMODA. El usuario necesita membresía activa y el permiso indicado en la descripción y en x-permission. Los GET públicos del catálogo requieren un negocio activo.

Cada microservicio genera /v3/api-docs y /v3/api-docs.yaml a partir de sus controladores y DTO. El Gateway publica los JSON mediante /openapi/{nombre-del-servicio}. Estas rutas de documentación permiten consulta anónima. Las rutas de negocio conservan sus reglas de autorización.

Los esquemas incluyen las validaciones declaradas en los DTO. Las respuestas exitosas usan los tipos y códigos HTTP declarados en los controladores. Los errores del controlador suelen usar application/problem+json con type, title, status, detail e instance. El filtro de negocio responde application/json con status y detail. Los errores de autenticación pueden tener cuerpo vacío y WWW-Authenticate. Los rechazos CORS pueden tener cuerpo de texto.

Los contratos documentan 400 por entrada inválida, 401 por JWT ausente o inválido, 403 por autorización, 404 por negocio o recurso inexistente y 409 por conflictos en escrituras. Las subidas de imágenes incluyen 413 por tamaño excesivo. Una consulta por ID de otro negocio devuelve 404 cuando el usuario tiene acceso al negocio solicitado.

Los permisos documentados corresponden a SecurityConfig. Cuando cambien las reglas de seguridad, actualiza también permission en OpenApiConfig del servicio. Las rutas y los esquemas se regeneran desde el código al reiniciar.

Para Angular se pueden descargar los JSON del Gateway e importarlos en herramientas compatibles con OpenAPI 3.1. Las operaciones Try it out ejecutan solicitudes reales, incluidas las escrituras.
