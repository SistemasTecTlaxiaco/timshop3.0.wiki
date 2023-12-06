

<body lang=ES-MX style='tab-interval:35.4pt;word-wrap:break-word'>
<!--StartFragment-->
<div align="center">


![image](https://github.com/isaireyesp1/ejercicio1/assets/80172078/dc8c7e1b-5345-445c-a7ef-1db8cdd2d732)

<br>
<br>
<br>

### RF-01 ALTA DE   USUARIO (REGISTRAR USUARIOS)
<br>




![image](https://github.com/isaireyesp1/ejercicio1/assets/80172078/7d7ac3a8-fa9b-44bc-b9b6-a4eec1b7e776)
<br>



RF-01 | ALTA DE   USUARIO (REGISTRAR USUARIOS)
-- | --
Objetivos   asociados | **OBJ-02** -- Aumentar la base de usuarios
Requisitos   asociados | **RI-01** -- Recopilar la información del usuario
Descripción | Permite a los clientes registrarse, crear una   cuenta y gestionar sus datos personales.
Precondición | El solicitante no es un usuario que esta registrado e intenta   registrarse en la plataforma.
Secuencia   normal | Paso | Acción
1 | Verificar disponibilidad: El   sistema de registro verifica que esté disponible y en funcionamiento.
2 | Conectar a Internet: El   usuario debe estar conectado a Internet.
3 | Acceder al sitio: El   usuario accede al sitio web de la aplicación.
4 | Proporcionar datos válidos: El   usuario proporciona datos obligatorios necesarios para el registro (nombre de   usuario, contraseña y dirección de correo electrónico).
5 | Cumplir con requisitos de formato: Los   datos proporcionados por el usuario cumplen con los requisitos de formato (por   ejemplo, una dirección de correo electrónico válida y una contraseña segura).
Postcondición | El usuario tuvo un registro exitoso y se realizara su validación
Excepción | Paso | Acción
5 | Duplicación de Usuario:   Si un usuario intenta registrarse con una   dirección de correo electrónico o un nombre de usuario que ya existe en el   sistema.
Rendimiento | Paso | Cola de   tiempo
3 | 3 segundos
Frecuencia esperada | 100 veces / hora
Comentarios | Ninguno









<br>
<br>
<br>


### RF-02 BAJA DE   LOS USUARIOS (ELIMINAR USUARIOS)
<br>



![image](https://github.com/isaireyesp1/ejercicio1/assets/80172078/34976140-c93f-40b1-959c-2dac01e86433)



RF-02 | BAJA DE   LOS USUARIOS (ELIMINAR USUARIOS)
-- | --
Objetivos   asociados | **OBJ-02** -- ●         Gestión de la Base de Datos.  <br>**OBJ-02** -- ●         Seguridad de Datos. <br>  **OBJ-02**● --          Cumplimiento Normativo. <br> **OBJ-02** -- ●         Reducción de Cargas del Servidor.  <br> **OBJ-02** -- ●         Liberación de Nombres de Usuario. <br>  **OBJ-02** -- ●         Ahorro de Recursos. <br>  **OBJ-02** -- ●         Seguridad Informática.
Requisitos   asociados | **RI-02** -- ●         Autenticación del Administrador. <br>  **RI-01** -- ●         Confirmación de Eliminación.  <br> **RI-02** -- ●         Registros de Auditoría.   <br>**RI-02** -- ●         Proceso de Eliminación Segura.   <br>**RI-01** -- ●         Notificación al Usuario.   <br>**RI-01** -- ●         Cumplimiento Legal.   <br>**RI-01** -- ●         Permisos y Roles de Usuario.
Descripción | La eliminación   de usuarios es una funcionalidad crítica en cualquier sistema que involucre   registros de usuario. A través de esta acción, los administradores pueden   retirar cuentas de usuarios por diversas razones, como cuentas inactivas,   cuentas duplicadas, violaciones de políticas de la plataforma o peticiones de   los propios usuarios.
Precondición | El usuario que realiza la acción de   eliminación debe estar autenticado y tener los permisos adecuados. Esto   podría requerir que el usuario sea un administrador o tenga un rol específico   que le permita realizar esta acción.
Secuencia   normal | Paso | Acción
1 | Autenticación y Autorización:   El usuario que   intenta eliminar a otro usuario debe autenticarse en el sistema,   proporcionando sus credenciales (por ejemplo, nombre de usuario y   contraseña).   El sistema   verifica las credenciales y autoriza al usuario para llevar a cabo la acción   de eliminación.
2 | Identificación del Usuario a Eliminar:   El usuario   autorizado identifica al usuario que se va a eliminar. Esto se puede hacer   buscando el nombre de usuario, dirección de correo electrónico u otro   identificador único.
3 | Confirmación de Eliminación (Opcional):   En algunos   casos, el sistema puede requerir una confirmación adicional por parte del   usuario que se eliminará.   El usuario a   eliminar podría recibir una notificación de que su cuenta está programada   para ser eliminada y se le da la oportunidad de confirmar o cancelar la   eliminación.
4 | Notificación al Usuario:   Si es   necesario, el usuario a eliminar podría recibir una notificación sobre la   eliminación inminente de su cuenta, proporcionando información sobre cómo   descargar o recuperar sus datos si es relevante.
5 | Ejecución de la Eliminación:   Una vez que se   han cumplido todas las condiciones y confirmaciones necesarias, el usuario   autorizado ejecuta la acción de eliminación en el sistema.
6 | Eliminación de Datos:   El sistema   procede a eliminar de manera segura y permanente todos los datos asociados   con la cuenta de usuario, incluyendo la información personal, registros de   actividad y cualquier otro dato relacionado.
Postcondición | El usuario seleccionado ha sido eliminado de   manera permanente del sistema y ya no tiene acceso a su cuenta ni a sus   datos.
Excepción | Paso | Acción
6 | Acceso No Autorizado:   Si un usuario   intenta eliminar a otro usuario o su propia cuenta sin los permisos   adecuados, se debe generar una excepción de "Acceso No Autorizado".   En este caso, el sistema debe notificar al usuario que no tiene los permisos   necesarios para realizar la eliminación y proporcionar información sobre a   quién contactar o qué pasos seguir para solicitar la eliminación de la   cuenta.
Rendimiento | Paso | Cola de   tiempo
6 | 3 segundos
Frecuencia esperada | 1 vez / hora
Comentarios | Ninguno


<br>
<br>
<br>

### RF-03  MODIFICACIÓN   DE LOS DATOS DE LOS USUARIOS
<br>





![image](https://github.com/isaireyesp1/ejercicio1/assets/80172078/0b09dab6-68f5-4cd3-91fe-d7845919dea2)


   
	

RF-03 | MODIFICACIÓN   DE LOS DATOS DE LOS USUARIOS
-- | --
Objetivos   asociados |**OBJ-02** -- ●         Mantener Datos Precisos.   <br>**OBJ-02** -- ●         Mejorar la Experiencia del Usuario.   <br>**OBJ-02** -- ●         Cumplir con la Regulación de Privacidad.   <br>**OBJ-02** -- ●         Proteger la Seguridad de la Cuenta.   <br>**OBJ-02** -- ●         Mantener el Perfil del Usuario.   <br>**OBJ-02** -- ●         Registrar Cambios.   <br>**OBJ-02** -- ●         Reducción de la Carga de Soporte al Cliente.
Requisitos   asociados | **RI-01** -- ●         Autenticación y Autorización   <br>**RI-01** -- ●         Confirmación de Identidad   <br>**RI-01** -- ●         Validación de Datos de Entrada   <br>**RI-01** -- ●         Historial de Cambios   <br>**RI-01** -- ●         Notificación de Cambios   <br>**RI-01** -- ●         Cumplimiento Legal y de Privacidad
Descripción | Permite a los usuarios y/o administradores   actualizar, editar o cambiar la información personal y de perfil de un   usuario registrado en la plataforma. Esta acción es fundamental para mantener   los perfiles de usuario actualizados, corregir datos erróneos y garantizar la   precisión de la información en el sistema.
Precondición | El usuario que   intenta modificar sus datos debe estar autenticado y haber iniciado sesión en   su cuenta.
Secuencia   normal | Paso | Acción
1 | Autenticación y Autorización:   El usuario   inicia sesión en su cuenta utilizando sus credenciales (nombre de usuario y   contraseña, o autenticación de dos factores).   El sistema   verifica la autenticación y otorga acceso al perfil del usuario.
2 | Selección de Datos a Modificar:   El usuario   selecciona los campos o datos específicos que desea modificar en su perfil.
3 | Ingreso de Nuevos Datos:   El usuario   ingresa los nuevos datos o actualizaciones en los campos seleccionados.
4 | Validación de Datos de Entrada:   El sistema   valida los datos ingresados por el usuario para asegurarse de que cumplan con   los requisitos mínimos y sean seguros.
5 | Verificación de Identidad (si es necesario):   Si se requiere   una verificación adicional, el sistema puede pedir al usuario que confirme su   identidad, generalmente mediante la contraseña actual o un método de   autenticación de dos factores.
6 | Confirmación de Cambios :   En algunos   casos, el sistema puede solicitar una confirmación por parte del usuario   antes de aplicar los cambios, especialmente si se trata de modificaciones   importantes o sensibles.
7 | Aplicación de Cambios:   Una vez que se   han validado los datos y, si es necesario, se ha confirmado la acción, el   sistema aplica los cambios en el perfil del usuario.
8 | Registro de Auditoría:   El sistema   registra la modificación en un registro de auditoría, incluyendo detalles   como quién realizó la modificación, cuándo se realizó y qué cambios se   efectuaron.
Postcondición | Los datos de   usuario seleccionados se han modificado con éxito y reflejan la información   ingresada por el usuario.
Excepción | Paso | Acción
8 | Falta de Autorización:   Cuando un   usuario intenta modificar los datos de otro usuario sin los permisos   adecuados, se debe generar una excepción de "Falta de   Autorización". En este caso, el sistema debe notificar al usuario que no   tiene los permisos necesarios para realizar la modificación y proporcionar   información sobre cómo obtener la autorización adecuada.
Rendimiento | Paso | Cola de   tiempo
8 | 200 segundos
Frecuencia   esperada | 10 veces / hora
Comentarios | Ninguno


<br>
<br>
<br>



### RF-04 CONSULTAR   USUARIOS

<br>

![image](https://github.com/isaireyesp1/ejercicio1/assets/80172078/72f386c0-bfef-4812-9f24-2dff49e050ed)

<br>


RF-04 | CONSULTAR   USUARIOS
-- | --
Objetivos   asociados |**OBJ-02** -- ●         Acceso a la Información de Usuario   <br>**OBJ-02** -- ●         Visualización de Perfiles   <br>**OBJ-02** -- ●         Búsqueda Eficiente   <br>**OBJ-02** -- ●         Gestión de Cuentas de Usuario   <br>**OBJ-02** -- ●         Atención al Cliente   <br>**OBJ-02** -- ●         Personalización de la Experiencia del Usuario   <br>**OBJ-02** -- ●         Segmentación de Usuarios
Requisitos   asociados |**RI-01** -- ●         Autenticación y Autorización   <br>**RI-01** -- ●         Protección de Datos Personales   <br>**RI-01** -- ●         Control de Acceso Granular   <br>**RI-01** -- ●         Búsqueda Eficiente   <br>**RI-01** -- ●         Registro de Auditoría   <br>**RI-01** -- ●         Protección contra la Exposición de   Datos Sensibles
Descripción | se refiere a la función que permite a los   usuarios autorizados y/o administradores acceder y obtener información sobre   los perfiles de usuarios registrados en la plataforma. Esta acción es   fundamental para la gestión de cuentas de usuario y para proporcionar   servicios personalizados
Precondición | El usuario que intenta consultar la   información de otros usuarios debe estar autenticado de manera segura en el   sistema, lo que significa que ha iniciado sesión con sus credenciales válidas   (nombre de usuario y contraseña o algún otro método de autenticación) y tiene   los permisos necesarios para acceder a la información de usuario.
Secuencia   normal | Paso | Acción
1 | Autenticación y Autorización:   El usuario se autentica en el sistema   utilizando sus credenciales válidas (nombre de usuario y contraseña u otro   método de autenticación).   El sistema verifica la autenticación y   determina si el usuario tiene los permisos necesarios para consultar   información de otros usuarios.
2 | Selección de Parámetros de Búsqueda:   El usuario puede seleccionar criterios de   búsqueda, como nombre de usuario, dirección de correo electrónico u otros   atributos, para especificar qué información de usuario desea consultar.
3 | Ejecución de la Consulta:   El usuario envía una solicitud de consulta al   sistema, que incluye los parámetros de búsqueda si se han especificado.
4 | Validación de Parámetros (si aplica):   El sistema valida los parámetros de búsqueda   para asegurarse de que sean válidos y cumplan con las políticas de seguridad   y privacidad.
5 | Recuperación de Datos de Usuario:   El sistema realiza la consulta de la base de   datos o repositorio de usuarios y recupera la información relevante de   acuerdo con los parámetros de búsqueda.
6 | Visualización de Resultados:   El sistema muestra los resultados de la   consulta al usuario en la interfaz. Puede ser una lista de perfiles de   usuarios que coinciden con los criterios de búsqueda.
Postcondición | La información   de usuario consultada se muestra en la interfaz del usuario de manera clara y   legible, de acuerdo con los parámetros de búsqueda especificados.
Excepción | Paso | Acción
6 | Búsqueda sin Resultados:   Si un usuario   realiza una consulta de búsqueda que no arroja resultados, se genera una   excepción de "Búsqueda sin Resultados". El sistema informa al   usuario que no se encontraron usuarios que coincidan con los criterios de   búsqueda y ofrece opciones de búsqueda alternativas.
Rendimiento | Paso | Cola de   tiempo
6 | 60 segundos
Frecuencia   esperada | 10 veces / hora
Comentarios | Ninguno

<br>
<br>
<br>





### RF-05 ALTA DE   PRODUCTOS (REGISTRAR PRODUCTOS)


<br>

![image](https://github.com/isaireyesp1/ejercicio1/assets/80172078/8eaf469d-6bd6-474a-a980-c98e6e178c7b)

<br>

RF-05 | ALTA DE   PRODUCTOS (REGISTRAR PRODUCTOS)
-- | --
Objetivos   asociados | **OBJ-01** -- ●         Gestión de Inventario   <br>**OBJ-01** -- ●         Publicación de Catálogo   <br>**OBJ-01** -- ●         Información Detallada de Productos   <br>**OBJ-01** -- ●         Categorización y Organización   <br>**OBJ-01** -- ●         Control de Precios y Disponibilidad   <br>**OBJ-01** -- ●         Gestión de Variaciones de Productos
Requisitos   asociados | **RI-03** -- ●         Autenticación y Autorización   <br>**RI-03** -- ●         Validación de Datos de Producto   <br>**RI-03** -- ●         Gestión de Imágenes y Multimedia   <br>**RI-03** -- ●         Categorización y Organización   <br>**RI-03** -- ●         Control de Precios y   Disponibilidad   <br>**RI-03** -- ●         Gestión de Variaciones de Producto
Descripción | La acción de   registrar productos implica la incorporación de nuevos productos al sistema   con el objetivo de que estén disponibles para su visualización y, en muchos   casos, para su compra por parte de los clientes.
Precondición | El usuario que intenta registrar un producto   debe estar autenticado en el sistema, lo que significa que ha iniciado sesión   con credenciales válidas
Secuencia   normal | Paso | Acción
1 | Autenticación y Autorización:   El usuario se autentica en el sistema,   ingresando sus credenciales válidas (nombre de usuario y contraseña u otro   método de autenticación).   El sistema verifica la autenticación y los   permisos del usuario para determinar si tiene la autorización necesaria para   registrar productos.
2 | Ingreso de Datos de Producto:   El usuario ingresa la información del   producto, que generalmente incluye el nombre del producto, una descripción,   el precio, las imágenes y otros atributos específicos del producto.   El usuario también puede asignar el producto a   categorías específicas, definir variantes si es necesario y especificar la   disponibilidad en el inventario.
3 | Validación de Datos de Producto:   El sistema valida los datos ingresados por el   usuario para asegurarse de que sean precisos y cumplan con los requisitos   mínimos. Esto puede incluir la verificación de campos obligatorios y el   formato correcto de los datos.
4 | Cumplimiento Legal y Regulatorio (si aplica):   El usuario debe asegurarse de que el producto   cumple con todas las regulaciones y normativas legales y regulatorias   aplicables, como las relacionadas con la seguridad del producto y el   etiquetado.
5 | Protección de Datos de Producto Sensibles:   Si el producto contiene información sensible,   el usuario debe garantizar que esta información se proteja de manera adecuada   y cumpla con las políticas de seguridad.
6 | Carga de Imágenes y Multimedia:   El usuario carga imágenes y otros medios   relacionados con el producto, que se utilizarán para representar el producto   en la plataforma. El sistema debe asegurarse de que estas imágenes cumplan   con las políticas de la plataforma.
7 | Revisión y Confirmación:   Antes de finalizar el registro del producto,   el usuario puede revisar la información ingresada y confirmar que es correcta   y completa.
Postcondición | El producto se   ha registrado con éxito en el sistema y se encuentra disponible en el   catálogo de productos de la plataforma.
Excepción | Paso | Acción
7 | Problema   Técnico:   Si se producen   problemas técnicos en el sistema que impiden el registro de productos, como   una caída del servidor, se genera una excepción de "Problema   Técnico". El sistema notifica al usuario sobre la situación y sugiere   volver a intentarlo más tarde.
Rendimiento | Paso | Cola de   tiempo
7 | 20 segundos
Frecuencia esperada | 1000 veces / semana
Comentarios | Ninguno
<br>
<br>
<br>




### RF-06 BAJA DE   PRODUCTOS (ELIMINAR PRODUCTOS)

<br>


![image](https://github.com/isaireyesp1/ejercicio1/assets/80172078/62788284-0258-44e0-a4d7-7bfbef2e4b1e)

<br>


RF-06 | BAJA DE   PRODUCTOS (ELIMINAR PRODUCTOS)
-- | --
Objetivos   asociados | **OBJ-02** -- ●         Mejora de la Experiencia del Cliente   <br>**OBJ-01** -- ●         Cumplimiento Regulatorio   <br>**OBJ-01** -- ●         Eliminación de Productos No Rentables   <br>**OBJ-01** -- ●         Ajuste de la Estrategia de Productos   <br>**OBJ-01** -- ●         Mejora de la Organización del Catálogo   <br>**OBJ-01** -- ●         Protección de Datos Sensibles
Requisitos   asociados |**RI-03** -- ●         Autenticación y Autorización   <br>**RI-03** -- ●         Selección de Productos a Eliminar   <br>**RI-03** -- ●         Confirmación de Eliminación   <br>**RI-03** -- ●         Cumplimiento Regulatorio
Descripción | Se refiere a la   función que permite a los usuarios autorizados, generalmente administradores   o vendedores, quitar productos específicos del catálogo de productos de la   plataforma.
Precondición | El sistema debe verificar que el usuario   tenga los permisos necesarios para realizar la acción de eliminar productos.   Esto implica comprobar si el usuario es un administrador o un usuario   autorizado para realizar esta tarea.
Secuencia   normal | Paso | Acción
1 | Selección de Productos a Eliminar:   Los usuarios   deben poder seleccionar los productos específicos que desean eliminar del   catálogo. Esto podría incluir una lista de productos con casillas de   verificación para seleccionar múltiples productos o una interfaz de selección   de productos específicos.
2 | Eliminación de productos:   Antes de que la   acción de eliminar se complete, los usuarios generalmente deben confirmar su   intención de eliminar los productos. Esto se hace para evitar eliminaciones   accidentales o no deseadas.
3 | Cumplimiento Regulatorio:   Los productos   que se eliminarán deben cumplir con las regulaciones y normativas aplicables.   Los usuarios deben asegurarse de que la eliminación de productos se realice   en cumplimiento con las leyes y regulaciones específicas de la industria o el   mercado.
4 | Protección de Datos Sensibles:   Si los   productos que se eliminan contienen información sensible o datos   confidenciales, los usuarios deben tomar medidas para proteger adecuadamente   estos datos durante el proceso de eliminación.
5 | Gestión de Variantes de Producto:   Si se manejan   productos con variantes, los usuarios deben poder seleccionar y eliminar   variantes específicas o productos padre/hijo, según corresponda.
Postcondición | Es el estado   del sistema una vez que se ha completado con éxito el proceso de eliminación   de productos.
Excepción | Paso | Acción
2 | Error en la Eliminación: Si ocurre un   error técnico o inesperado durante la eliminación de productos, como una interrupción   del sistema o un fallo en la base de datos, se debe manejar adecuadamente y   proporcionar un mensaje de error al usuario.
Rendimiento | Paso | Cola de   tiempo
2 | 20 segundos
Frecuencia   esperada | 1000 veces / semana
Comentarios | Ninguno



<br>
<br>
<br>


### RF-07 MODIFICAR   DATOS DEL PRODUCTO

<br>


![image](https://github.com/isaireyesp1/ejercicio1/assets/80172078/08b25b06-864d-40b2-a2d7-f5cf22257174)

<br>



RF-07 | MODIFICAR   DATOS DEL PRODUCTO
-- | --
Objetivos   asociados | **OBJ-01** -- ●         Actualización de la Información del Producto   <br>**OBJ-01** -- ●         Mejora de la Presentación del Producto   <br>**OBJ-01** -- ●         Cumplimiento de Regulaciones y Estándares   <br>**OBJ-01** -- ●         Optimización de la Estrategia de Precios   <br>**OBJ-01** -- ●         Gestión de Variantes de Producto    <br>**OBJ-01** -- ●         Control de Inventario
Requisitos   asociados | **RI-03** -- ●         Autenticación y Autorización   <br>**RI-03** -- ●         Selección de Producto y Campos   Editables   <br>**RI-03** -- ●         Validación de Datos de Producto   <br>**RI-03** -- ●         Protección de Datos Sensibles
Descripción | Se refiere a la   función que permite a los usuarios autorizados actualizar y editar la   información relacionada con un producto específico en el catálogo de   productos
Precondición | Los usuarios   que intentan modificar datos de productos deben estar autenticados en el   sistema, lo que significa que han iniciado sesión con credenciales válidas
Secuencia   normal | Paso | Acción
1 | Selección del Producto:   El usuario   navega por el catálogo de productos o utiliza una función de búsqueda para   encontrar el producto que desea modificar.   El usuario   selecciona el producto específico que necesita modificarse.
2 | Acceso a Campos Editables:   El sistema   proporciona al usuario acceso a los campos de datos del producto que son   editables. Esto puede incluir campos como el nombre del producto, la   descripción, el precio, las imágenes y otros atributos.
3 | Visualización de Datos Actuales:   Antes de   realizar cambios, el sistema muestra al usuario los datos actuales del   producto. El usuario puede revisar esta información para verificar su   exactitud.
4 | Edición de Campos:   El usuario   realiza las modificaciones necesarias en los campos de datos del producto,   como cambiar el nombre, la descripción o el precio.   El sistema   permite al usuario guardar los cambios a medida que los realiza.
5 | Validación de Datos:   El sistema   valida los datos ingresados por el usuario para asegurarse de que cumplan con   los requisitos, como el formato del precio o la longitud de la descripción.   Si se detectan   errores, se muestra un mensaje de error y se le pide al usuario que realice   las correcciones necesarias.
6 | Protección de Datos Sensibles:   Si el producto   contiene información sensible, el sistema garantiza que esta información se   proteja adecuadamente durante el proceso de modificación.
7 | Confirmación de Cambios:   El usuario   revisa las modificaciones realizadas y confirma su intención de guardar los   cambios.   El sistema   solicita una confirmación final antes de guardar los cambios.
Postcondición | Los datos del   producto seleccionado se han actualizado con éxito según las modificaciones   realizadas por el usuario.
Excepción | Paso | Acción
7 | Errores Técnicos: Si ocurre un error técnico en el   sistema durante el proceso de modificación, como una interrupción del   servicio o una falla en la base de datos, se debe manejar adecuadamente y   proporcionar un mensaje de error al usuario.
Rendimiento | Paso | Cola de   tiempo
7 | 100 segundos
Frecuencia   esperada | 100 veces / semana
Comentarios | Ninguno
<br>
<br>
<br>




### RF-08 CONSULTAR   PRODUCTOS

<br>



![image](https://github.com/isaireyesp1/ejercicio1/assets/80172078/836616dd-3926-4209-b4a6-2c4643438645)

 <br> 


RF-08 | CONSULTAR   PRODUCTOS
-- | --
Objetivos   asociados |  **OBJ-01** -- ●         Visualización de Información de Producto   <br>**OBJ-01** -- ●         Búsqueda Eficiente de Productos   <br>**OBJ-01** -- ●         Comparación de Productos   <br>**OBJ-01** -- ●         Acceso a Disponibilidad en Tiempo Real   <br>**OBJ-01** -- ●         Facilitar la Experiencia del Cliente
Requisitos   asociados |  **RI-03** -- ●         Acceso a la Base de Datos de Productos   <br>**RI-03** -- ●         Interfaz de Usuario Intuitiva   <br>**RI-03** -- ●         Motor de Búsqueda Eficiente   <br>**RI-03** -- ●         Información Actualizada   <br>**RI-03** -- ●         Comparación de Productos
Descripción | Se refiere a la   capacidad de los usuarios de una tienda en línea o sistema de gestión de   productos para buscar, ver y acceder a información detallada sobre los   productos disponibles en el catálogo.
Precondición | Los usuarios   deben tener una conexión a Internet activa para acceder al sistema en línea y   consultar los productos.   El sistema de   gestión de productos, incluyendo la base de datos de productos y la interfaz   de usuario, debe estar en funcionamiento y disponible para su uso.
Secuencia   normal | Paso | Acción
1 | Navegación al Catálogo de Productos:   El usuario   navega al catálogo de productos, generalmente haciendo clic en una sección de   productos o utilizando la barra de búsqueda.
2 | Búsqueda de Productos:   El usuario   puede utilizar una función de búsqueda para encontrar productos específicos   ingresando palabras clave, nombres de productos o categorías.
3 | Exploración de Productos:   El usuario   navega por la lista de productos disponibles, que se muestra en una página de   resultados. Puede desplazarse hacia abajo para ver más productos.
4 | Visualización de Detalles:   Cuando el   usuario encuentra un producto de interés, hace clic en el producto para ver   más detalles. Esto muestra una página individual del producto.
5 | Detalle del Producto:   En la página de   detalles del producto, el usuario puede ver información detallada, que puede   incluir el nombre del producto, descripción, precio, imágenes,   disponibilidad, atributos y especificaciones.
6 | Comparación de Productos:   El usuario   puede comparar el producto actual con otros productos similares si la función   de comparación está disponible.
Postcondición | El usuario ha   consultado y visualizado información detallada sobre los productos de su   interés, incluyendo nombres, descripciones, precios, imágenes y otros   atributos.
Excepción | Paso | Acción
2 | Acceso No Autorizado:   Si un usuario   intenta consultar productos que requieren acceso autorizado y no ha iniciado   sesión o no tiene los permisos necesarios, se podría generar una excepción de   "Acceso No Autorizado". El sistema notificaría al usuario que no   tiene permisos para acceder a la información y proporcionaría instrucciones   sobre cómo obtener la autorización adecuada.
Rendimiento | Paso | Cola de   tiempo
2 | 10 segundos
Frecuencia   esperada | 1000 veces / semana
Comentarios | Ninguno

<br>
<br>
<br>



### RF-09 ALTA DE   VENTA (REGISTRAR VENTA)

<br>


![image](https://github.com/isaireyesp1/ejercicio1/assets/80172078/4757d4ed-ab8a-4954-a8ba-e716b6fdb796)

<br>



RF-09 | ALTA DE   VENTA (REGISTRAR VENTA)
-- | --
Objetivos   asociados | **OBJ-03** -- ●         Registro de Transacción   <br>**OBJ-03** -- ●         Actualización de Inventario   <br>**OBJ-03** -- ●         Cálculo de Precio Total   <br>**OBJ-03** -- ●         Procesamiento de Pagos   <br>**OBJ-03** -- ●         Generación de Recibos o Facturas   <br>**OBJ-03** -- ●         Seguimiento de Ventas
Requisitos   asociados | **RI-02** -- ●         Interfaz de Usuario Intuitiva   <br>**RI-02** -- ●         Captura de Detalles de Producto   <br>**RI-02** -- ●         Cálculo de Precio Total   <br>**RI-02** -- ●         Gestión de Inventario   <br>**RI-02** -- ●         Procesamiento de Pagos   <br>**RI-02** -- ●         Generación de Recibos o Facturas
Descripción | Se refiere al   proceso de documentar y registrar una transacción comercial en un sistema de   gestión de ventas y transacciones. Esta acción implica la captura de detalles   sobre los productos o servicios vendidos, el cálculo del precio total de la   venta, la actualización del inventario, el procesamiento de pagos y la   generación de documentos como recibos o facturas.
Precondición | Si el usuario   está registrado en la tienda en línea, inicia sesión en su cuenta. Si no,   puede continuar como invitado.
Secuencia   normal | Paso | Acción
1 | Navegación y Selección de Productos:   El usuario navega por la tienda en línea,   busca productos y selecciona los que desea comprar. Agrega los productos al   carrito de compras.
2 | Revisión del Carrito de Compras:   El usuario revisa los productos en su carrito   de compras, verifica la cantidad, los precios y cualquier descuento aplicado.
3 | Proceso de Pago:   El usuario procede al proceso de pago, donde   proporciona la información necesaria, que puede incluir la dirección de envío   y los detalles de pago. El sistema calcula el precio total de la venta,   incluyendo impuestos y gastos de envío.
4 | Selección del Método de Pago:   El usuario elige el método de pago, que puede   ser una tarjeta de crédito, una tarjeta de débito, una billetera electrónica,   transferencia bancaria u otros métodos disponibles.
5 | Confirmación de la Venta:   El usuario revisa y confirma todos los   detalles de la venta, incluyendo la dirección de envío y los productos comprados.
Postcondición | El estado del   sistema refleja que la compra se ha realizado con éxito, y los productos   seleccionados han sido registrados y se han deducido del inventario.
Excepción | Paso | Acción
5 | Error de Pago: Puede ocurrir un error en la   validación del pago, como una tarjeta de crédito rechazada o una transacción   no autorizada.
Rendimiento | Paso | Cola de   tiempo
5 | 60 segundos
Frecuencia   esperada | 2000 veces / semana
Comentarios | Ninguno

<br>
<br>
<br>




### RF-10 BAJA DE   VENTA (ELIMINAR VENTA)

<br>

![image](https://github.com/isaireyesp1/ejercicio1/assets/80172078/5c0a0381-bee1-4882-a98e-62897ce67d14)

<br>


RF-10 | BAJA DE   VENTA (ELIMINAR VENTA)
-- | --
Objetivos   asociados | **OBJ-03** -- ●         Corrección de Errores   <br>**OBJ-03** -- ●         Gestión de Devoluciones   <br>**OBJ-03** -- ●         Mantenimiento del Historial de Ventas   <br>**OBJ-03** -- ●         Cumplimiento de Políticas de Devolución   <br>**OBJ-03** -- ●         Protección de Datos de Pago
Requisitos   asociados |  **RI-02** -- ●         Identificación de la Venta a   Eliminar   <br>**RI-02** -- ●         Autenticación y Autorización   <br>**RI-02** -- ●         Verificación de Razonabilidad   <br>**RI-02** -- ●         Registro de Auditoría   <br>**RI-02** -- ●         Cumplimiento de Políticas Internas
Descripción | Se refiere a la   capacidad de un sistema de gestión de ventas y transacciones para permitir a   los usuarios, generalmente personal autorizado, eliminar una transacción de   venta previamente registrada en el sistema
Precondición | El sistema de   gestión de ventas y transacciones debe estar operativo y disponible para su   uso. El sistema debe estar en línea y accesible.
Secuencia   normal | Paso | Acción
1 | Acceso a la Función de Eliminación:   Una vez que el   usuario ha iniciado sesión, el sistema debe proporcionar acceso a la función   de eliminación de ventas. Esta función generalmente está restringida a roles   específicos, como administradores o personal de soporte.
2 | Selección de la Venta a Eliminar:   El usuario   identifica la venta que desea eliminar, ya sea mediante un número de orden,   una fecha de transacción u otro identificador único. Selecciona la venta que   se va a eliminar.
3 | Verificación   de Razonabilidad:   El sistema   puede llevar a cabo una verificación de razonabilidad para garantizar que la   eliminación sea válida. Esto puede incluir la revisión de políticas internas   y la verificación de que la venta cumple con los criterios para la   eliminación.
4 | Confirmación de Eliminación:   Una vez que se   ha verificado la razonabilidad de la eliminación, el usuario confirma la   acción de eliminar la venta. Esto generalmente implica hacer clic en un botón   de "Eliminar" o una acción similar.
5 | Registro de Auditoría:   El sistema   registra la eliminación de la venta en un registro de auditoría. Esto incluye   quién realizó la eliminación, la fecha y hora en que se realizó y la razón de   la eliminación.
6 | Actualización de Datos:   El sistema   actualiza los registros de ventas y cualquier otra información relevante para   reflejar la eliminación de la venta. Esto puede incluir la actualización de   informes financieros y contables.
Postcondición | La venta   seleccionada se ha eliminado con éxito del sistema y ya no figura en los   registros de ventas activas.
Excepción | Paso | Acción
2 | Venta No Encontrada: Si el sistema   no puede encontrar la venta que se intenta eliminar debido a errores en la   identificación o a problemas de sincronización de datos.
Rendimiento | Paso | Cola de   tiempo
2 | 60 segundos
Frecuencia   esperada | 2000 veces / semana
Comentarios | Ninguno

<br>
<br>
<br>



### RF-11 MODIFICAR   DATOS DE LA VENTA

<br>

![image](https://github.com/isaireyesp1/ejercicio1/assets/80172078/1b8222b0-63bd-4adb-b052-fcd17a0c887a)
<br>


RF-11 | MODIFICAR   DATOS DE LA VENTA
-- | --
Objetivos   asociados | **OBJ-03** -- ●         Corrección de Errores   <br>**OBJ-03** -- ●         Gestión de Devoluciones y Cambios   <br>**OBJ-03** -- ●         Mantenimiento del Historial de Ventas   <br>**OBJ-03** -- ●         Registro de Auditoría   <br>**OBJ-03** -- ●         Actualización de Inventarios
Requisitos   asociados | **RI-02** -- ●         Identificación de la Venta a   Modificar   <br>**RI-02** -- ●         Autenticación y Autorización   <br>**RI-02** -- ●         Verificación de Razonabilidad   <br>**RI-02** -- ●         Registro de Auditoría   <br>**RI-02** -- ●         Cumplimiento de Políticas Internas
Descripción | Se refiere a la   capacidad de un sistema de gestión de ventas y transacciones para permitir a   los usuarios realizar cambios en los detalles de una venta previamente   registrada en el sistema
Precondición | Permite a los   usuarios corregir errores cometidos al ingresar una venta, como selecciones   incorrectas de productos, precios erróneos o cantidades inexactas.
Secuencia   normal | Paso | Acción
1 | Acceso a la Función de Modificación:   Una vez que el   usuario ha iniciado sesión, el sistema debe proporcionar acceso a la función   de modificación de datos de venta. Esta función generalmente está restringida   a roles específicos, como administradores o personal de ventas.
2 | Selección de la Venta a Modificar:   El usuario   identifica la venta que desea modificar, ya sea mediante un número de orden,   fecha de transacción u otro identificador único. Selecciona la venta que se   va a modificar.
3 | Modificación de Datos de Venta:   El sistema   permite al usuario realizar las modificaciones necesarias en los detalles de   la venta, como cambios en productos, cantidades, precios u otra información   relevante. El usuario introduce los nuevos datos o realiza los ajustes   requeridos.
4 | Verificación de Cambios:   El sistema   verifica los cambios realizados por el usuario para asegurarse de que sean razonables   y cumplan con las políticas internas y regulaciones aplicables.
5 | Confirmación de Modificación:   Una vez que se   han verificado los cambios, el usuario confirma la modificación de datos de   venta. Esto generalmente implica hacer clic en un botón de   "Guardar" o una acción similar.
Postcondición | Los datos de la   venta seleccionada se han modificado con éxito de acuerdo con los cambios   realizados por el usuario.
Excepción | Paso | Acción
5 | Modificación No Autorizada: Si un usuario no autorizado intenta modificar datos de venta,   el sistema debe mostrar un mensaje de error y evitar que se complete la   acción.
Rendimiento | Paso | Cola de   tiempo
5 | 60 segundos
Frecuencia   esperada | 50 veces / semana
Comentarios | Ninguno

<br>
<br>
<br>






### RF-12 CONSULTAR   VENTAS

<br>



![image](https://github.com/isaireyesp1/ejercicio1/assets/80172078/bb1a24d7-f9df-4492-a795-c92a2a467b28)

<br>



RF-12 | CONSULTAR   VENTAS
-- | --
Objetivos   asociados | **OBJ-03** -- ●         Acceso a Datos de Ventas   <br>**OBJ-03** -- ●         Búsqueda y Filtro Efectivos   <br>**OBJ-03** -- ●         Visualización de Detalles   <br>**OBJ-03** -- ●         Resumen de Ventas   <br>**OBJ-03** -- ●         Seguimiento de Estado de Ventas   <br>**OBJ-03** -- ●         Generación de Informes
Requisitos   asociados | **RI-02** -- ●         Interfaz de Usuario Intuitiva   <br>**RI-02** -- ●         Búsqueda y Filtro Avanzados   <br>**RI-02** -- ●         Visualización de Detalles de   Ventas   <br>**RI-02** -- ●         Generación de Informes   <br>**RI-02** -- ●         Velocidad y Rendimiento
Descripción | Se refiere a la   capacidad de un sistema de gestión de ventas y transacciones de permitir a   los usuarios acceder y obtener información detallada sobre las ventas   registradas en el sistema
Precondición | El usuario que   intenta consultar las ventas debe haber iniciado sesión en su cuenta en el   sistema y estar debidamente autenticado. Esto garantiza que solo el personal   autorizado tenga acceso a esta función.
Secuencia   normal | Paso | Acción
1 | Acceso a la Función de Consulta:   Una vez que el   usuario ha iniciado sesión, el sistema proporciona acceso a la función de   consulta de ventas. Esta función generalmente está restringida a roles   específicos, como personal de ventas, gerentes o administradores.
2 | Especificación de Criterios de Búsqueda:   El usuario   especifica los criterios de búsqueda para identificar las ventas que desea   consultar. Los criterios pueden incluir rango de fechas, cliente, producto,   estado de la venta u otros parámetros relevantes.
3 | Ejecución de la Consulta:   El usuario   ejecuta la consulta, lo que provoca que el sistema busque y filtre las ventas   según los criterios especificados.
4 | Visualización de Resultados:   El sistema   muestra los resultados de la consulta en una lista o tabla. Cada entrada   representa una venta y muestra detalles como productos vendidos, cantidades,   precios, fechas y otros datos relevantes.
5 | Navegación en Resultados:   El usuario   puede navegar entre los resultados, explorar ventas específicas y seleccionar   una venta para obtener más detalles.
6 | Generación de Informes:   El usuario   puede generar informes o análisis de datos de ventas basados en los   resultados de la consulta. Esto es útil para la toma de decisiones y el   análisis financiero.
Postcondición | El usuario   tiene acceso a detalles completos de las ventas consultadas, lo que incluye   información sobre productos vendidos, cantidades, precios, fechas y otros   datos relevantes.
Excepción | Paso | Acción
3 | Errores en los Criterios de Búsqueda: Si los criterios de búsqueda especificados por el usuario   contienen errores o no son válidos, el sistema debe mostrar un mensaje de   error y proporcionar orientación sobre cómo corregirlos.
Rendimiento | Paso | Cola de   tiempo
3 | 20 segundos
Frecuencia   esperada | 2000 veces / semana
Comentarios | Ninguno


</div>
<!--EndFragment-->
</body>

</html>
