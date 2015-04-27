# Atributos de calidad

Para el desarrollo del proyecto se definieron nueve (9) escenarios de atributos de calidad que están direccionados  con los objetivos del proyecto.

<table><tr><td colspan='2'><b>Escenario </b>QAS001</td></tr><tr><td colspan='2'><b>Descripción: </b>Durante la navegación normal de un usuario del sitio, consulta de productos, agregar al carrito de compras y/o compras de los mismo, el sistema debe captura la información relevante del comportamiento del usuario, sin afectar el desempeño normal del sitio en términos de tiempos de respuesta y usabilidad del mismo.</td></tr><tr><td><b>Afecta</b></td><td>Performance</td></tr><tr><td colspan='2'><b>Validación del escenario</b></td></tr><tr><td><b>Origen del Estímulo</b></td><td>Usuarios del sitio</td></tr><tr><td><b>Estímulo</b></td><td>Consulta de productos, Agregar productos al carrito, Compra de productos.</td></tr><tr><td><b>Entorno</b></td><td>Operación normal</td></tr><tr><td><b>Artefacto</b></td><td>Componente de captura</td></tr><tr><td><b>Respuesta</b></td><td>captura y almacenamiento del comportamiento de navegación del usuario</td></tr><tr><td><b>Medida de la Respuesta</b></td><td>El desempeño del sitio no se debe ser afectado en tiempos de respuesta y usabilidad o navegabilidad.</td></tr><tr><td colspan='2'><b>Justificación: </b>Es importante que la experiencia de navegabilidad y respuesta del sitio por parte de un usuario no cambie al momento de agregarle los scripts de captura. Para el usuario, este proceso debe ser trasparente, es decir, el usuario no tiene porque conocer que el script está en funcionamiento. Esto puede afectar la imagen del sitio.</td></tr><tr><td><b>Importancia</b></td><td>High</td></tr><tr><td><b>Difcultad Técnica</b></td><td>Medium</td></tr></table>

<table><tr><td colspan='2'><b>Escenario </b>QAS002</td></tr><tr><td colspan='2'><b>Descripción: </b>En temporadas de promociones cuando el sitio tiene una alta concurrencia de usuarios, el sistema debe ser capaz de capturar toda la información del comportamiento del usuario, consulta de productos, agregar al carrito de compras y/o compras de los mismos, en menos de 1 segundo cada uno.</td></tr><tr><td><b>Afecta</b></td><td>Performace</td></tr><tr><td colspan='2'><b>Validación del escenario</b></td></tr><tr><td><b>Origen del Estímulo</b></td><td>Usuarios del sitio</td></tr><tr><td><b>Estímulo</b></td><td>Consulta de productos, Agregar productos al carrito, Compra de productos.</td></tr><tr><td><b>Entorno</b></td><td>Alta concurrencia de usuarios</td></tr><tr><td><b>Artefacto</b></td><td>Componente de captura</td></tr><tr><td><b>Respuesta</b></td><td>Captura y almacenamiento del comportamiento de navegación del usuario</td></tr><tr><td><b>Medida de la Respuesta</b></td><td>Captura de la información del comportamiento de navegación del usuario en menos de 1 segundo cada uno.</td></tr><tr><td colspan='2'><b>Justificación: </b>El objetivo del sistema es capturar los hábitos de navegación de los usuarios dentro de un sitio, sobretodo en temporadas de promociones donde hay tasas más altas de usuarios y donde más información de navegación se puede capturar para los análisis posteriores.</td></tr><tr><td><b>Importancia</b></td><td>High</td></tr><tr><td><b>Difcultad Técnica</b></td><td>High</td></tr></table>

<table><tr><td colspan='2'><b>Escenario </b>QAS003</td></tr><tr><td colspan='2'><b>Descripción: </b>La visualización de los productos relevante para el usuario en el sitio, debe hacerse en menos de 1 segundo luego de que el sistema haya captura la información de navegación.</td></tr><tr><td><b>Afecta</b></td><td>Performace</td></tr><tr><td colspan='2'><b>Validación del escenario</b></td></tr><tr><td><b>Origen del Estímulo</b></td><td>Usuarios del sitio</td></tr><tr><td><b>Estímulo</b></td><td>Consulta de productos, Agregar productos al carrito, Compra de productos.</td></tr><tr><td><b>Entorno</b></td><td>Operación normal.
Alta concurrencia de usuarios</td></tr><tr><td><b>Artefacto</b></td><td>Componente de análisis de datos</td></tr><tr><td><b>Respuesta</b></td><td>Visualización de productos de interés para el usuario</td></tr><tr><td><b>Medida de la Respuesta</b></td><td>Visualización de los productos relevantes para el usuario en menos de 1 segundo luego de hacer captura la información de comportamiento de navegación.</td></tr><tr><td colspan='2'><b>Justificación: </b>Mientras el usuario va navegando dentro del sitio, el sistema debe estar en la capacidad de ofrecerle información de relevante rápidamente sobre productos relacionados a sus intereses con el fin de ofrecerle una experiencia más personalizada en tiempo real.</td></tr><tr><td><b>Importancia</b></td><td>High</td></tr><tr><td><b>Difcultad Técnica</b></td><td>High</td></tr></table>

<table>
	<tr><td colspan="2"><b>Escenario </b>QAS004</td></tr>
	<tr><td colspan="2"><b>Descripción: </b>El administrador del sitio realiza la instalación del componente de captura a través de la inserción de un script en los encabezados del sitio web.</td></tr>
	<tr><td><b>Afecta</b></td><td>Portabilidad</td></tr>
	<tr><td colspan="2"><b>Validación del escenario</b></td></tr>
	<tr><td><b>Origen del Estímulo</b></td><td>Administrador del sitio web</td></tr>
	<tr><td><b>Estímulo</b></td><td>Inserción del script del componente de rastreo en el sitio web.</td></tr>
	<tr><td><b>Entorno</b></td><td>"Operación normal"</td></tr>
	<tr><td><b>Artefacto</b></td><td>Componente de captura</td></tr>
	<tr><td><b>Respuesta</b></td><td>El componente de rastreo finaliza su instalación y se activa la captura y almacenamiento del comportamiento de navegación del usuario.</td></tr>
	<tr><td><b>Medida de la Respuesta</b></td><td>Instalación del componente de captura no importando la tecnologia que se utilice en el sitio web.</td></tr>
	<tr><td colspan="2"><b>Justificación: </b>El objetivo del componente de captura es poder instalarse en cualquier sitio web no importando la tecnologia o los frameworks utilizados para crearlo.</td></tr>
	<tr><td><b>Importancia</b></td><td>High</td></tr>
	<tr><td><b>Dif. Técnica</b></td><td>High</td></tr>
</table>

<table>
	<tr><td colspan="2"><b>Escenario </b>QAS005</td></tr>
	<tr><td colspan="2"><b>Descripción: </b>En caso de que exista una falla en la recolección de los datos de navegación el sistema debe ser capaz de detectar la falla y levantar un servicio alterno para guardar la información de la navegación del usuario.</td></tr>
	<tr><td><b>Afecta</b></td><td>Disponibilidad</td></tr>
	<tr><td colspan="2"><b>Validación del escenario</b></td></tr>
	<tr><td><b>Origen del Estímulo</b></td><td>Componente externo o interno</td></tr>
	<tr><td><b>Estímulo</b></td><td>Caida del componente.</td></tr>
	<tr><td><b>Entorno</b></td><td>"Operación normal"</td></tr>
	<tr><td><b>Artefacto</b></td><td>Componente de captura</td></tr>
	<tr><td><b>Respuesta</b></td><td>Informar al operador de la caida, y levantar servicio alterno para guardar la informacion de navegacion en un repositorio temporal. Al solucionarse el inconveniente se realiza una sincronizacion de datos entre el repositorio temporal y el principal.</td></tr>
	<tr><td><b>Medida de la Respuesta</b></td><td>Los datos guardados en el modulo de captura de informacion deben ser iguales a los movimientos del usuario en los sitios web.</td></tr>
	<tr><td colspan="2"><b>Justificación: </b>El objetivo del sistema es capturar los hábitos de navegación de los usuarios dentro de un sitio aun cuando exista algun fallo. Cuando exista fallos en algun componente o servidor, el sistema debe ser capaz de detectar el problema y bajar el servicio normal de captura de navegacion y luego levantar un servicio alterno para el guardado de la informacion de navegacion en un repositorio alterno.</td></tr>
	<tr><td><b>Importancia</b></td><td>High</td></tr>
	<tr><td><b>Dif. Técnica</b></td><td>High</td></tr>
</table>

<table>
	<tr><td colspan="2"><b>Escenario </b>QAS006</td></tr>
	<tr><td colspan="2"><b>Descripción: </b>Cuando un usuario navega en un sitio y se envia la informacion de la navegacion a la central, se debe validar que el sitio este registrado y que el identificador si corresponda al sitio.</td></tr>
	<tr><td><b>Afecta</b></td><td>Seguridad</td></tr>
	<tr><td colspan="2"><b>Validación del escenario</b></td></tr>
	<tr><td><b>Origen del Estímulo</b></td><td>Sitio no autorizado</td></tr>
	<tr><td><b>Estímulo</b></td><td>Ingreso de informacion desde un sitio no autorizado.</td></tr>
	<tr><td><b>Entorno</b></td><td>Operacion normal</td></tr>
	<tr><td><b>Artefacto</b></td><td>Componente de captura</td></tr>
	<tr><td><b>Respuesta</b></td><td>Bloquear el acceso a los servicios desde sitios no autorizados.</td></tr>
	<tr><td><b>Medida de la Respuesta</b></td><td>Debe existir 0 registros de navegación de sitios diferentes a los registrados.</td></tr>
	<tr><td colspan="2"><b>Justificación: </b>Es importante que el sistema valide que solo se tenga acceso a los servicios desde sitios registrados, y que no se pueda suplantar los sitios, a traves de la validacion del identificador que se envia en el script. Esto permite entregar a los sitios informacion veraz de la navegacion del usuario..</td></tr>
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
	<tr><td><b>Medida de la Respuesta</b></td><td>Este análisis se debe realiar en menos de 1 segundo de tal forma que para el siguiente paso de navegación del usuario se pueda ir presentando la información de instares obtenida.</td></tr>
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