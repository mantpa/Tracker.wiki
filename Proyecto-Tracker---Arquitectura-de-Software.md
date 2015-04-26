# Equipo de Trabajo

* Ingeniero Jose Rafael Barraza Di Filippo
* Ingeniero Manuel Antonio Patiño Buelvas
* Ingeniero Juan David Yepes Gonzáles

# Contexto del Problema
El sistema debe poder capturar el comportamiento de navegación que realiza un usuario en un sitio web, incluso para usuarios anónimos. Lo ideal es que en algún momento se pueda llegar a asociar todo el rastro que se tiene de una navegación con una dirección de correo, para poder determinar a futuro con esta data el comportamiento del usuario y sus intereses y poder llegar a definir un "perfil" para él.

Igual se debe brindar una experiencia de navegación “dinámica” al usuario. Dinámica en el sentido que la información que va visualizando el usuario en el sitio está definida por el perfil que se ha logrado definir de él por rastros anteriores y además poder ofrecer periódicamente vía correo electrónico información de interés a ese usuario.

En la [Figura 1](https://docs.google.com/a/jwj-system.com/file/d/0BzuapDBlgU1JdmdMTWRUcE13STA/edit){:target="_blank"} se puede visualizar el levantamiento de las actividades que se desean realizar para cumplir las metas trazadas del proyecto.

# Key Players

Este proyecto tiene varios participantes interesados en su desarrollo y desde varias perspectivas distintas:

* El Ingeniero Lenin David Lozano Argel, desde la perspectiva de la arquitectura que se va a plantear y a desarrollar dentro del proyecto.
* El Ingeniero Stibenzon Cañas Sanchez, desde la perspectiva de gestión y metodología a emplear para controlar el proyecto.
* Dueños de sitios de comercio electrónico como Coordiutil.com, debido a su interés en los hábitos de navegación y compra de sus clientes a través del sitio, que a futuro le ofrezca herramientas de marketing para ser más competitivos y ofrecer más valor a sus clientes.

# Atributos de Calidad

**Escenario QAS001**	
_**Descripción:**_ Durante la navegación normal de un usuario del sitio, consulta de productos, agregar al carrito de compras y/o compras de los mismo, el sistema debe caputar la información relevante del comportamiento del usuario, sin afectar la navegabilidad y los tiempos de respuesta del sitio.	
Afecta:	Performance
**Validación del Escenario.**	
_**Origen del Estímulo:**_ Usuarios del sitio.
_**Estímulo:**_ Consulta de productos, Agregar productos al carrito, Compra de productos.
_**Entorno:**_ Operación normal.
_**Artefacto:**_ Componente de captura.
_**Respuesta:**_ Captura y almacenamiento del comportamiento de navegación del usuario.
_**Medida de la Respuesta:**_ El desempeño del sitio no se debe ser afectado en tiempos de respuesta y navegabilidad.
_**Justificación:**_ Es importante que la experiencia de navegabilidad y respuesta del sitio por parte de un usuario no cambie al momento de agregarle los scripts de captura. Para el usuario, este proceso debe ser trasparente, ya que esta en juego la reputación del sitio.

# Requerimientos Funcionales

# Restricciones