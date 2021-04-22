# Módulo node-postgres
Para la creación de esta API se utilizará un módulo node-postgres. node-postgres es una colección de módulos de node.js para interactuar con la base de datos PostgreSQL. Tiene soporte para devolución de llamada(callbacks), promesas, async/await, agrupamiento de conexiones (connection pooling), entre otras. 


# Conexión con la base de datos con Node.js
Se creó un archivo llamado `queries.js`, dicho archivo se crearán todas las consultas a la base de datos. Ya que este archivo realizará consultas a la base de datos será necesario configurar una conexión con PostgreSQL. A continuación se mostrará el archivo `dbconfig.js` para la conexión a la base de datos.
```
 exports.dbconfig = {
    user: 'postgres',
    host: 'localhost',
    database: 'Prueba',
    password: 'contraseña',
    port: 5432,
};
```
El anterior codigo exporta el código para luego ser cargado en `queries.js` como se muestra:

```
const dbconfig = require('./dbconfig')

const Pool = require('pg').Pool

const pool = new Pool(dbconfig.dbconfig)
```
