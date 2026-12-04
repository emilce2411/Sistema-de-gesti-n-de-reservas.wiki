# Modelo de Datos y Base de Datos

La base de datos de **SmartBooking Coworking** se gestiona en **MySQL** (`reserva`) mediante los modelos y migraciones de Django (`0001` a `0004`), siguiendo criterios de normalización (3FN) y consistencia referencial.

## Entidades Principales

### Tabla `api_usuario` (`Usuario`)
Almacena las cuentas de clientes y administradores registradas en la plataforma.

- `id` (`INT`, `PRIMARY KEY`, autoincremental): Identificador único del usuario.
- `nombre` (`VARCHAR`, `NOT NULL`): Nombre y apellido del usuario o cliente.
- `email` (`VARCHAR`, `UNIQUE`, `NOT NULL`): Correo electrónico utilizado para autenticación y contacto.
- `telefono` (`VARCHAR`, opcional): Teléfono de contacto del usuario.
- `password` (`VARCHAR`, `NOT NULL`): Contraseña almacenada con hash seguro (`make_password`).
- `rol` (`VARCHAR`, por defecto `'cliente'`): Define el perfil de acceso (`cliente` o `admin`).

### Tabla `api_reserva` (`Reserva`)
Registra los turnos de reserva de la sala única de coworking.

- `id` (`INT`, `PRIMARY KEY`, autoincremental): Identificador único de la reserva.
- `fecha` (`DATE`, `NOT NULL`): Día asignado para el uso de la sala.
- `hora_inicio` (`TIME`, `NOT NULL`): Hora de inicio del bloque reservado.
- `hora_fin` (`TIME`, `NOT NULL`): Hora de finalización del turno (`hora_fin > hora_inicio`).
- `estado` (`VARCHAR`, por defecto `'Confirmada'`): Estado de la reserva (`Confirmada`, `Cancelada`, etc.).
- `usuario_id` (`INT`, `FOREIGN KEY` -> `api_usuario.id`, `ON DELETE PROTECT`): Usuario titular de la reserva.

### Tabla `api_tokenusuario` (`TokenUsuario`)
Almacena los tokens de autenticación emitidos para los usuarios.

- `id` (`INT`, `PRIMARY KEY`, autoincremental): Identificador del registro de token.
- `key` (`VARCHAR`, `UNIQUE`, `NOT NULL`): Clave del token enviada en la cabecera `Authorization: Token <key>`.
- `creado` (`DATETIME`, `NOT NULL`): Fecha y hora de creación del token.
- `usuario_id` (`INT`, `UNIQUE`, `FOREIGN KEY` -> `api_usuario.id`, `ON DELETE CASCADE`): Relación `1:1` con el usuario autenticado.

## Relaciones

- **Usuario — Reserva (`1:N`):** Un `Usuario` puede tener múltiples `Reserva`, y cada `Reserva` pertenece a un único `Usuario`. La eliminación está protegida con `PROTECT` (`on_delete=models.PROTECT`) para evitar perder el historial de reservas.
- **Usuario — TokenUsuario (`1:1`):** Cada `Usuario` posee su registro de token asociado en `api_tokenusuario`.

## Modelo Relacional

- `api_usuario` (**id** [PK], nombre, email [UQ], telefono, password, rol)
- `api_reserva` (**id** [PK], fecha, hora_inicio, hora_fin, estado, **usuario_id** [FK -> api_usuario.id, PROTECT])
- `api_tokenusuario` (**id** [PK], key [UQ], creado, **usuario_id** [FK -> api_usuario.id, UQ])

## Diagramas

- **DER (`img/DER_reserva.png`):** Diagrama Entidad-Relación del modelo de datos.
- **Modelo Relacional:** Esquema relacional con claves primarias y foráneas (incluir imagen/captura en la Wiki).
- **Diagrama de clases simplificado:** Clases principales de backend (`Usuario`, `Reserva`, `TokenUsuario`, serializers, viewsets, autenticación) y frontend (`AuthService`, `ApiService`, `authInterceptor`, componentes de login, registro, reservas y gestión de usuarios).
<img width="535" height="727" alt="Captura de pantalla 2026-12-04 161659" src="https://github.com/user-attachments/assets/48a0eee2-4103-4f6c-8d1d-5b35b6fb9c05" />
<img width="960" height="731" alt="Captura de pantalla 2026-12-04 164908" src="https://github.com/user-attachments/assets/55cf8bb0-58f9-42f7-a146-64fc1b55c3a8" />
<img width="1536" height="1024" alt="Diagrama de Clases SmartBooking Coworking" src="https://github.com/user-attachments/assets/8c4f6d62-a61d-41b5-9fb3-22258086be57" />
