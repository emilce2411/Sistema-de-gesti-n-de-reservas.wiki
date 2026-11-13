Para garantizar la consistencia de la información y evitar redundancias, la estructura de la base de datos de SmartBooking Solutions fue diseñada cumpliendo con la Tercera Forma Normal (3FN).

🧩 Entidades Principales
Tabla usuario:
Almacena los datos de los clientes y administradores registrados en la plataforma.

id (INT, Primary Key, Autoincremental): Identificador único del usuario.

nombre (VARCHAR, Not Null): Nombre y apellido del usuario o cliente.

email (VARCHAR, Unique, Not Null): Correo electrónico utilizado para la autenticación y contacto.

password (VARCHAR, Not Null): Credencial de acceso cifrada.

rol (VARCHAR, Default 'cliente'): Define los permisos dentro del sistema (Administrador o Cliente).

Tabla reserva:
Registra las operaciones de reserva de la sala de coworking.

id (INT, Primary Key, Autoincremental): Identificador único de la reserva.

fecha (DATE, Not Null): Día asignado para el uso de la sala.

hora_inicio (TIME, Not Null): Hora de inicio del bloque reservado.

hora_fin (TIME, Not Null): Hora de finalización del turno.

estado (VARCHAR, Default 'Confirmada'): Estado actual de la reserva (Confirmada, Cancelada, Pendiente).

usuario_id (INT, Foreign Key): Clave foránea que vincula la reserva con el usuario que la solicitó.

🔗 Relación
Tipo: Uno a Muchos (1:N). Un Usuario puede realizar múltiples registros de Reservas a lo largo del tiempo, pero cada Reserva pertenece de forma exclusiva a un único Usuario.
<img width="142" height="527" alt="DER_reserva drawio" src="https://github.com/user-attachments/assets/bed4e334-8125-4f84-970a-048ea17e2840" />
