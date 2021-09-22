**# El lenguaje HTML por Jorge Moncada**
 
HTML son las siglas de HyperText Markup Language, que puede traducirse como lenguaje de marcas o marcado de hipertexto.

El lenguaje HTML se emplea para crear las páginas web. Es muy fácil ver el código HTML de una página web, la opción exacta cambia de un navegador a otro y también puede cambiar de una versión a otra de un mismo navegador, pero suelen tener un nombre similar:

Ver código fuente de la página en Google Chrome y Mozilla Firefox.
Ver código fuente en Internet Explorer y Opera.
El lenguaje HTML tiene muchas etiquetas, pero aplicando el Principio de Pareto (la regla del 80-20), sólo hay que conocer bien el 20% de las etiquetas, ya que con ellas se crea el 80% del contenido de las páginas web. Las etiquetas más importantes son:

html
head
meta
title
link
style
script
body
p
a
strong
em
img
form
input
select
textarea
table
tr
th
td
blockquote
hr
ul
ol
li
div
span

En las siguientes lecciones vas a aprender la estructura básica de una página web y el uso de las etiquetas que más se suelen utilizar. Pero antes, te proponemos que aprendas algunas cosas de la historia de HTML.


fORMULARIOS

form: empieza y termina el formulario
action:atributo requerido para form, expecifica la URL o direccion donde especifique la ubicacion de los datos de la peticion.
method:forma de enviar la informacion, get o post por defecto Get
get: metodo utilizado al navegar, formulario de busqueda, datos visibles, limitada,favoritos.
post: formulario de registro, contraseñas, sin limite, ficheros, datos no visibles.
accept-charset: UTF-8 o ISO 8859-1 (alfabeto latino).
enctype: tipo de codificacion, 
	defecto application/x-www-form-urlencoded: convertira todos los espacios en signos suma y los caracteres especiales en valores ascii hexadecimal.
	multipart/form-data: para subir ficheros mediante el formulario.
	text/plain: convierte los espacios en signos suma
input: definir texto, casillas de verificacion, casillas de opcion(radio), archivos, texto enmascarado(password), ocultos, botones.
text. <input ...../>
	atributos de input
	name: texto, nombre del campo para el envio.
	type: en que se conviertira el control, por defecto es tipo text:texto, 
maxlength="numero", definir el numero maximo de caracteres a insertar
size="numero" definir el tamaño en numero de caracteres, estilo.
value="texto" indica el valor que tiene este campo por defecto.
checkbox:casilla de verificacion, 
name="nombre"
checked="checked" colocar la seleccion o chulito automaticamente
value="valor a enviar"

radio:casilla de opcion, botones radio, solo es posible seleccionar un valor
name="nombre"
checked="checked"
value"valor a enviar"

file:subir fichero al formulario
<form enctype="multipart/form-data"
	<input type="file"...> ...</form>

password:texto enmascarado, para mostrar astericos
hidden:campo oculto, 
button:boton, 
type="submit" envia al formulario
type="reset" reinicia el formulario
type="button"
type="image" imagen como boton; atributos alt:texto alternativo, src: ruta a la imagen. css
value="texto del boton"

submit:boton de enviar, image:imagen como boton de enviar, reset:boton de limpiar.
	disabled: deshabilita el campo para que no sea utilizado; disabled="disabled".
	readonly: para solo lectura parecido a disabled pero el texto es posible seleccionarlo y copiarlo.
	value: necesitan de este atributo para terminar su funcionalidad.
checkbox.
radio.
file.
password.
hidden.
button.
submit: enviar el formulario
image.
reset

Select: genera listas desplegables y de seleccion multiple. 3 o mas opciones

	<select name="" multiple="multiple"> .... </select>
	name=""
	multiple="multiple"
	<option value="valor"> texto a mostrar</option>
	<optgroup label="texto a mostrar"> <option....</optgroup> agrupar diferentes opciones

Textarea: insertar grandes cantidades de texto.

	name=""
	cols="numero de ancho", 20 por defecto
	rows="numero de alto", 2 por defecto

Label: mejora las usabilidad y la accesibilidad de los formularios. asocia un texto a un control. picar en texto en vez de una casilla.

	for="identificador"
	EJ:
	<form>
		<label for="html">HTML</label>
		<input type="radio" name="tema" id="html"/><br/>
		<label for="css">CSS</label>
		<input type="radio" name="tema" id="css"
	</form>

Fieldset: Agrupa elementos de un formulario que estan asociados entre si por medio de un marco.

	legend  
	
	<fieldset><legend>Titulo del grupo</legend>
	Nombre:<input type="text">
	email:<input type="text">
	</fieldset>
