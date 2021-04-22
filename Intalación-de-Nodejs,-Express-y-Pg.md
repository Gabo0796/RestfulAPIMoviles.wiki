NodeJS es un motor de JavaScript el cual utliza un modelo de entrada y salida sin bloqueo controlado por eventos que lo hace ligero y eficiente. Es un servidor eficiente y muy utilizado por los desarrolladores de aplicaciones cliente-servidor. Su gestor de paquetes oficial es NPM.

# Instalación (Ubuntu)
Para poder instalar NodeJS, primero se debe abrir la consola de comandos de linux y copiar los siguientes comandos.
1. Primero actualice su índice de paquetes locales:
```
sudo apt-get update
```
2. A continuación instale NodeJS:
```
sudo apt-get install nodejs
```
Si desea comprobar que la instalación se realizó con éxito, puede consultar a `node`el número de versión instalada:
```
node -v
```

## Instalación del gestor de paquetes (NPM)
También convendrá instalar `npm`, que es el administrador de paquetes de NodeJS. Se puede instalar ejecutando el siguiente comando en la terminal:
```
sudo apt-get install npm
```
# Instalación de Express
Express es un framework para NodeJs que proporciona funcionalidades como enrutamiento, opciones para gestionar sesiones y cookie entre otras cosas. Para instalar Express se deben ejecutar los siguientes pasos.

Primero, se debe crear un directorio que contenga la aplicación, éste se convertirá en la dirección de trabajo.
```
mkdir api
cd api
```
Utilice el comando npm init para crear un archivo `package.json` para la aplicación.
`npm init`

El anterior comando solicita varios elementos como, por ejemplo, el nombre, la versión, la descripción, entre otros. Si desea puede pulsar enter para aceptar valores preedeterminados, sin embargo puede hacer una exepción para el siguiente:

`entry point: (index.js)`

Especifique `app.js` o el nombre que desee para el archivo principal. Si desea que sea index.js, pulse enter.

A continuación, instale Express en el directorio y guárdelo en la lista de dependeicias. Por ejemplo 
```
npm install Express --save
```

Si desea instalarlo temporalmente, omita la opción --save
``` 
npm install Express
```
# Instalación de pg
Pg es un framework para NodeJs que proporciona funcionalidades para conectarse a bases de datos postgreSQL. Para instalar pg se deben ejecutar los siguientes pasos.

```
npm install pg --save
```

Si desea instalarlo temporalmente, omita la opción --save
``` 
npm install pg
```
