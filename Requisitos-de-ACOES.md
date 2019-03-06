# Requisitos de sistema
## Requisitos funcionales:

- El sistema proporcionará un listado de los niños que pueden ser apadrinados junto a una descripción.

- El sistema permitirá a los usuarios registrados solicitar el apadrinamiento.

- El sistema proporcionará un servicio de registro/login.

- El sistema proporcionará un mensaje de confirmación de registro.

- El sistema proporcionará información de contacto.

- Se proporcionará una opción para comentar sobre los apadrinamientos.

- El sistema habilitara una forma de pago telemática.

- El sistema contará con un historial de pagos.

- La página web deberá tener distintos tipos de permisos dependiendo del usuario que acceda.

- Deberá tener los siguientes apartados: 

      1. Gestión de becas: el usuario accederá a la base de datos de niños para apadrinarlo. 
      2. CCJ.
      3. Populorum: aquí apareceran las casas de ayuda. 

- La base de datos debe estar en un servidor web. 

- Existirán 3 tipos de usuarios:

      1. Usuario autorizado. Este contendrá todos los datos del usuario normal con la diferencia de que el campo autorizado será true. 
      2. Socios/usuario. Id, nombre, apellidos, estado, NIF, dirección, población, código postal, provincia, teléfono, correo electrónico, agente, relación, certificado si/no, sector, fecha de alta, fecha de baja y observaciones. 
      3. Joven o niño. Id, nombre, apellidos, estado, beca, sexo, agente, foto, fecha de nacimiento, fecha de entrada, proyecto donde actua, fecha salida del proyecto donde actúa, fecha de alta, fecha de salida de acoes, grado del curso, colonia/comunidad a la que pertenece, colonia en la que vive y observaciones.  

- También es necesario que las ayudas lleven un registro. Deberemos tener un apartado donde podamos ver todo lo que recauda la organización y hacia donde se destina esa ayuda. 

## Requisitos no funcionales:

- La página deberá cargar antes de 2 segundos.

- Lo colores irán en consonancia a los de la empresa que nos contratan. 

- Las contraseñas serán encriptadas en la base de datos.
 
- El sistema proporcionará un mensaje de error si un proceso no acaba con éxito.

- El sistema mostrará error si faltan datos en el registro y no dejará terminar el proceso.

- Los datos modificados en la base de datos deben ser actualizados en menos de 2 segundos.

- El sistema no revelará información privada de los usuarios a terceros.

- La interfaz deberá ser intuitiva para el usuario.

- Se podrá ejecutar en todos los navegadores web.

- La contraseña de los usuarios deberá tener una longitud mínima de 8 caracteres.