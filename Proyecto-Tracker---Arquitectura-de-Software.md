# Equipo de Trabajo

* Ingeniero Jose Rafael Barraza Di Filippo
* Ingeniero Manuel Antonio Patiño Buelvas
* Ingeniero Juan David Yepes Gonzáles

# Contexto del Problema
El sistema debe poder capturar el comportamiento de navegación que realiza un usuario en un sitio web, incluso para usuarios anónimos. Lo ideal es que en algún momento se pueda llegar a asociar todo el rastro que se tiene de una navegación con una dirección de correo, para poder determinar a futuro con esta data el comportamiento del usuario y sus intereses y poder llegar a definir un "perfil" para él.

Igual se debe brindar una experiencia de navegación “dinámica” al usuario. Dinámica en el sentido que la información que va visualizando el usuario en el sitio está definida por el perfil que se ha logrado definir de él por rastros anteriores y además poder ofrecer periódicamente vía correo electrónico información de interés a ese usuario.

En la [Figura 1](https://docs.google.com/a/jwj-system.com/file/d/0BzuapDBlgU1JdmdMTWRUcE13STA/edit) se puede visualizar el levantamiento de las actividades que se desean realizar para cumplir las metas trazadas del proyecto.

# Key Players

Este proyecto tiene varios participantes interesados en su desarrollo y desde varias perspectivas distintas:

* El Ingeniero Lenin David Lozano Argel, desde la perspectiva de la arquitectura que se va a plantear y a desarrollar dentro del proyecto.
* El Ingeniero Stibenzon Cañas Sanchez, desde la perspectiva de gestión y metodología a emplear para controlar el proyecto.
* Dueños de sitios de comercio electrónico como Coordiutil.com, debido a su interés en los hábitos de navegación y compra de sus clientes a través del sitio, que a futuro le ofrezca herramientas de marketing para ser más competitivos y ofrecer más valor a sus clientes.

# Atributos de Calidad

Para el desarrollo del proyecto se definieron nueve (9) escenarios de atributos de calidad que están direccionados  con los objetivos del proyecto.

<table>
	<tr><td colspan="2"><b>Escenario </b>QAS001</td></tr>
	<tr><td colspan="2"><b>: </b>Durante la navegación normal de un usuario del sitio, consulta de productos, agregar al carrito de compras y/o compras de los mismo, el sistema debe caputar la información relevante del comportamiento del usuario, sin afectar la navegabilidad y los tiempos de respuesta del sitio.</td></tr>
	<tr><td><b>Afecta</b></td><td>Performance</td></tr>	
	<tr><td colspan="2"><b>Validación del escenario</b></td></tr>
	<tr><td><b>Origen del Estímulo</b></td><td>Usuarios del sitio</td></tr>
	<tr><td><b>Estímulo</b></td><td>Consulta de productos, Agregar productos al carrito, Compra de productos.</td></tr>
	<tr><td><b>Entorno</b></td><td>Operación normal</td></tr>
	<tr><td><b>Artefacto</b></td><td>Componente de captura</td></tr>
	<tr><td><b>Respuesta</b></td><td>captura y almacenamiento del comportamiento de navegación del usuario</td></tr>
	<tr><td><b>Medida de la Respuesta</b></td><td>El desempeño del sitio no se debe ser afectado en tiempos de respuesta y navegabilidad.</td></tr>
	<tr><td colspan="2"><b>Justificación: </b>Es importante que la experiencia de navegabilidad y respuesta del sitio por parte de un usuario no cambie al momento de agregarle los scripts de captura. Para el usuario, este proceso debe ser trasparente, ya que esta en juego la reputación del sitio.</td></tr>
	<tr><td><b>Importancia</b></td><td>High</td></tr>
	<tr><td><b>Difcultad Técnica</b></td><td>Medium</td></tr>
</table>

<table>
	<tr><td colspan="2"><b>Escenario </b>QAS002</td></tr>
	<tr><td colspan="2"><b>Descripción: </b>En temporadas de promociones cuando el sitio tiene una alta concurrencia de usuarios, el sistema debe ser capaz de capturar toda la información del comportamiento del usuario, consulta de productos, agregar al carrito de compras y/o compras de los mismo, en menos de 1 segundo.</td></tr>
	<tr><td><b>Afecta</b></td><td>Performance</td></tr>
	<tr><td colspan="2"><b>Validación del escenario</b></td></tr>
	<tr><td><b>Origen del Estímulo</b></td><td>Usuarios del sitio</td></tr>
	<tr><td><b>Estímulo</b></td><td>Consulta de productos, Agregar productos al carrito, Compra de productos.</td></tr>
	<tr><td><b>Entorno</b></td><td>Alta concurrencia de usuarios</td></tr>
	<tr><td><b>Artefacto</b></td><td>Componente de captura</td></tr>
	<tr><td><b>Respuesta</b></td><td>Captura y almacenamiento del comportamiento de navegación del usuario</td></tr>
	<tr><td><b>Medida de la Respuesta</b></td><td>Captura de la información del comportamiento de navegación del usuario en menos de 1 segundo.</td></tr>
	<tr><td colspan="2"><b>Justificación: </b>El objetivo del sistema es capturar los hábitos de navegación de los usuarios dentro de un sitio, sobretodo en temporadas de promociones donde hay tasas mas altas de usuarios y donde más información de navegación se puede capurar para los análisis posteriores.</td></tr>
	<tr><td><b>Importancia</b></td><td>High</td></tr>
	<tr><td><b>Dif. Técnica</b></td><td>High</td></tr>
</table>

<table>
	<tr><td colspan="2"><b>Escenario </b>QAS003</td></tr>
	<tr><td colspan="2"><b>Descripción: </b>La visualización de los productos relevante para el usuario en el sitio, debe hacerse en menos de 1 segundo al momento de que el sistema conosca su comportamiento.</td></tr>
	<tr><td><b>Afecta</b></td><td>Performance</td></tr>
	<tr><td colspan="2"><b>Validación del escenario</b></td></tr>
	<tr><td><b>Origen del Estímulo</b></td><td>Usuarios del sitio</td></tr>
	<tr><td><b>Estímulo</b></td><td>Consulta de productos, Agregar productos al carrito, Compra de productos.</td></tr>
	<tr><td><b>Entorno</b></td><td>"Operación normal, Alta concurrencia de usuarios"</td></tr>
	<tr><td><b>Artefacto</b></td><td>Componente de análisis de datos</td></tr>
	<tr><td><b>Respuesta</b></td><td>Visualización de productos de interés para el usuario</td></tr>
	<tr><td><b>Medida de la Respuesta</b></td><td>La visualización de estos productos debe hacerse en menos de 1 segundo luego de hacer captura la información de navegación.</td></tr>
	<tr><td colspan="2"><b>Justificación: </b>Mientras el usuario va navegando dentro del sitio, el sistema debe estar e la capacidad de ofrecerle información de interés rapidamente sobre productos relacionados a sus intereses con el fin de ofrecerle una experiencia más personalizada en tiempo real.</td></tr>
	<tr><td><b>Importancia</b></td><td>High</td></tr>
	<tr><td><b>Dif. Técnica</b></td><td>High</td></tr>
</table>

<table>
	<tr><td colspan="2"><b>Escenario </b>QAS007</td></tr>
	<tr><td colspan="2"><b>Descripción: </b>Cuando se captura información de navegación del usuario, se debe analizar esta información para determinar que información de interes se le presenta al usuario en su navegación. Debe hacerse en menos de 1 segundo.</td></tr>
	<tr><td><b>Afecta</b></td><td>Performance</td></tr>
	<tr><td colspan="2"><b>Validación del escenario</b></td></tr>
	<tr><td><b>Origen del Estímulo</b></td><td>Captura de información</td></tr>
	<tr><td><b>Estímulo</b></td><td>Consulta de productos, Agregar productos al carrito, Compra de productos.</td></tr>
	<tr><td><b>Entorno</b></td><td>"Operación normal"</td></tr>
	<tr><td><b>Artefacto</b></td><td>Componente de analisis de información</td></tr>
	<tr><td><b>Respuesta</b></td><td>Construir con la información de navegación capturada la información de interes para el usuario que esta navegando.</td></tr>
	<tr><td><b>Medida de la Respuesta</b></td><td>Este análisis se debe realiar en menos de 1 segundo de tal forma que para el siguiente paso de navegación del usuario se pueda ir presentando la información de instares obtenida</td></tr>
	<tr><td colspan="2"><b>Justificación: </b>Es importante que al usuario se le pueda entregar información de interés de su navegación lo antes posible para estimular la posible venta del sitio.</td></tr>
	<tr><td><b>Importancia</b></td><td>High</td></tr>
	<tr><td><b>Dif. Técnica</b></td><td>High</td></tr>
</table>

<table>
	<tr><td colspan="2"><b>Escenario </b>QAS008</td></tr>
	<tr><td colspan="2"><b>Descripción: </b>Cuando se cumplan los criterios de envio de correo remarketing, se debe programar y enviar el correo a los usuarios que corresponda con la informacion de interes que se tenga para los criterios cumplidos.</td></tr>
	<tr><td><b>Afecta</b></td><td>Performance</td></tr>
	<tr><td colspan="2"><b>Validación del escenario</b></td></tr>
	<tr><td><b>Origen del Estímulo</b></td><td>Criterios de envio de correo cumplidos</td></tr>
	<tr><td><b>Estímulo</b></td><td>Criterios de envio de correo cumplidos.</td></tr>
	<tr><td><b>Entorno</b></td><td>"Operación normal"</td></tr>
	<tr><td><b>Artefacto</b></td><td>Componente de programación y envío de correos</td></tr>
	<tr><td><b>Respuesta</b></td><td>Programación y envío del correo remarketing al usuario que corresponda.</td></tr>
	<tr><td><b>Medida de la Respuesta</b></td><td>Se debe enviar el correo al usuario.</td></tr>
	<tr><td colspan="2"><b>Justificación: </b>Es importante que el usuario reciba informacion de interes por correo remarketing teniendo en cuenta que se han cumplido los criterios definidos por el administrador del sistema, buscando con esto estimular posibles ventas en el sitio.</td></tr>
	<tr><td><b>Importancia</b></td><td>Medium</td></tr>
	<tr><td><b>Dif. Técnica</b></td><td>Medium</td></tr>
</table>

<table>
	<tr><td colspan="2"><b>Escenario </b>QAS009</td></tr>
	<tr><td colspan="2"><b>Descripción: </b>Cuando se tenga informacion de interes para mostrar a un usuario en el sitio web, se debe utilizar la plantilla que se haya definido con el administrador del sitio web y se debe visualizar donde se establecio y cumpliendo con los criterios de filtros de la información que se hayan definido (Productos nuevos, vistos por otros usuarios, mas vendidos, etc).</td></tr>
	<tr><td><b>Afecta</b></td><td>Usabilidad</td></tr>
	<tr><td colspan="2"><b>Validación del escenario</b></td></tr>
	<tr><td><b>Origen del Estímulo</b></td><td>Navegación de usuarios del sitio</td></tr>
	<tr><td><b>Estímulo</b></td><td>Resultado de información para mostrar en la página que navega el usuario</td></tr>
	<tr><td><b>Entorno</b></td><td>"Operación normal"</td></tr>
	<tr><td><b>Artefacto</b></td><td>Componente de visualización de información de interes al usuario en el sitio web.</td></tr>
	<tr><td><b>Respuesta</b></td><td>Debe utilizarce la plantilla de presentación de los productos que se haya indicado por el administrador del sitio, se debe mostrar en el lugar indicado por el administrador.</td></tr>
	<tr><td><b>Medida de la Respuesta</b></td><td>Se debe pintar esta información junto con el resto de la información de la pagina sin afectar la navegación del usuario ni la presentación de la página.</td></tr>
	<tr><td colspan="2"><b>Justificación: </b>Es importante que al usuario se le presente la información de interes que corresponda con la pagina que esta visualizando y que esta cumpla con los criterios predefinidos por el administrador del sistema, tanto de tipo de informacion como de plantillas y posicion dentro de la pagina donde se deben mostrar. Esto con el proposito de estimular a posibles ventas en el sitio.</td></tr>
	<tr><td><b>Importancia</b></td><td>High</td></tr>
	<tr><td><b>Dif. Técnica</b></td><td>Medium</td></tr>
</table>

# Requerimientos Funcionales

<table>
	<tr><td colspan="2"><b>Historia de Usuario </b>HU001</td></tr>
	<tr><td colspan="2"><b>Nombre: </b>Rastrear informacion de navegacion</td></tr>
	<tr><td colspan="2"><b>Descripción: </b>Yo como dueño de un sitio web quiero guardar la información del comportamiento de navegación del usuario para ser analizada posteriormente y en base a esta poder ofrecer una mejor experiencia de usuario y me ayuda a la toma de decisiones comerciales.</td></tr>
	<tr><td><b>Prioridad</b></td><td>Alta</td></tr>
	<tr><td><b>Impacto</b></td><td>Alta</td></tr>
	<tr><td><b>Talla</b></td><td>L</td></tr>
	<tr><td colspan="2"><b>Criterios de Aceptación: </b>Cada vez que un usuario del sitio, ya sea anónimo o un usuario registrado, visite una pagina de un producto, se debe capturar la información relevante del producto como categorizacion, marca, precio y del usuario y debe ser almacenada en un repositorio.</td></tr>
</table>

# Restricciones