El núcleo del servidor expone una API RESTful robusta que procesa las solicitudes HTTP del frontend mediante serializadores y vistas basadas en clases (APIView), garantizando validaciones estrictas en el ingreso de datos.

🔌 Endpoints Principales
Gestión de Usuarios:

POST /api/usuarios/ - Registro de nuevos usuarios en el sistema.

POST /api/login/ - Autenticación y validación de credenciales.

Gestión de Reservas:

GET /api/reservas/ - Listado completo de reservas activas e historiales.

POST /api/reservas/ - Creación de una nueva reserva horaria para la sala.

PUT /api/reservas/<id>/ - Modificación o actualización de los datos de una reserva existente.

DELETE /api/reservas/<id>/ - Cancelación y eliminación lógica o física de la reserva.