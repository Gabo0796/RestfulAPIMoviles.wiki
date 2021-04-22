Para la creación de una restful api, debemos tener una base de datos, es por esto que a continuación mostraremos una serie de pasos a seguir para la creación de esta.


# Configuración del Usuario

1. Para iniciar a trabajar en PosgreSQL, lo haremos desde el usuario que tiene predeterminado.

`sudo su postgres psql`

2. Luego configuraremos la contraseña del usuario.

`ALTER USER postgres WITH PASSWORD 'contraseña';`


***

# Creando la base de datos

1. Para crear la base de datos sobre la que se va a trabajar, escribiremos en el shell la siguiente instrucción. 

`CREATE DATABASE Prueba;`

2. Ahora asignaremos todos los privilegios de la base creado a nuestro usuario.

`grant all privileges on database Prueba to postgres;`

3. Crearemos las tablas que conformaran la base de datos.

```
create table Estudiante (
	idEstudiante int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
	nombre varchar(100),
	apellidos varchar(150),
	fechaNacimiento date,
	telefono varchar(20),
	correoElectronico varchar(70)
);

create table Carrera (
	idCarrera int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
	carrera varchar(100)
);

create table citaMatricula (
	idCita int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
	idEstudiante int,
	idCarrera int,
	cita timestamp,
	tiempoSesion time,
	foreign key (idEstudiante) references Estudiante(idEstudiante),
	foreign key (idCarrera) references Carrera(idCarrera)
);

```