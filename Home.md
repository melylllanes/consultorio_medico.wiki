# Welcome to the consultorio_medico wiki!

## Acerca de:
Este proyecto simula los procesos básico de un consultorio médico, donde se puede dar de alta doctores y paciente, también se pueden crear citas para relacionar el paciente con el doctor.

## Proyecto:

### Clases incluidas:
* Base de datos: en esta clase se hace la conexión a la base de datos y residen todo los métodos para el alta de pacientes, doctores, y citas, también para su relación.
* ConsultorioAdmin: en esta clase en donde se implementa el menú donde el usuario podrá interactuar con el para hacer uso de las funciones que la aplicación brinda.
* Usuario:en esta clase se implementan los atributos del usuario como su respectivos metodos.

### Metodos:
` BaseDatos(String db)`
* para hacer la conexion con la base de datos.

`List<Usuario> obtenerCredenciales(String nombre, String password)`
* obtener el usuario y password de la tabla usuarios.

` boolean agregarDoctor(String nombre, String apellido, String especialidad)`
* agregar doctor a la base de datos.

`listarDoctores()`
* listar doctores de la tabla doctor.

` boolean agregarPaciente(String nombre, String apellido)`
* agregar a pacientes la base de datos.

`listarPacientes()`
* listar pacientes de la tabla paciente.

` boolean agregarCita(String fecha, String hora, String motivo, String id_paciente, String id_doctor) `
* agregar citas a la base de datos.

`listarCita()`
* listar las citas de la tabla cita.

` listarDoctorCitas(String doctor_citas)`
* listar las citas del doctor escogido.

` listarPacienteCitas(String paciente_citas)`
* listar las citas del paciente escogido.

## Guías:

La base de datos viene incluida en el programa, por lo cual no hay que configurarla.
Para ejecutarlo solo necesitar darle clic en run, pones la credenciales y te lleva a un menu con la diferentes opciones que el programa brinda.



