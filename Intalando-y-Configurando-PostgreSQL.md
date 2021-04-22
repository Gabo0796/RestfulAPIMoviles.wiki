Para iniciar con este trabajo, debemos instalar en nuestra computadora PostgreSQL, cabe destacar que nuestro ambiente de desarrollo es Linux. A continuación mostráremos los pasos a seguir:

# Instalación

1. Cada vez que instalemos algo en nuestro sistema, debemos actualizarlo con la siguiente sintaxis.

  `sudo apt update`

2. Para instalar PostgreSQL vamos a poner lo siguiente en nuestra terminal.

  `sudo apt-get install postgresql postgresql-contrib`



# Configuración 

1. Para ingresar a PostgreSQL lo debemos hacer con el usuario que viene de manera predeterminada, este se llama "postgres", iniciaremos de la siguiente manera:

  `sudo su postgres`

2.  Para acceder al shell de postgres escribiremos el siguiente comando:

`psql`

3. Crearemos un nuevo usuario para que este ligado a la base de datos que se va a crear. 

`createuser "nombre"`

4. Para iniciar sesión dentro del usuario creado, lo haremos de la siguiente forma:

`psql -U "nombre"` 

Nota: En caso de presentar un error al conectarse al usuario, colocaremos el siguiente comando:

`sudo nano /etc/postgresql/12/main/pg_hba.conf` 

En este archivo cambiaremos la autentifincación de "peer" a "md5"