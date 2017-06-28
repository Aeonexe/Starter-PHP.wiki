Algunas meta etiquetas, así como clases en body y html pueden ser añadidas mediante los arreglos en las variables $headers y $headers_static


Incluye $headers en cada página

\`$headers = array(
\	'html_class' 	=> 'page',
\	'body_class' 	=> 'home',
\	'title'		=> 'Home Pages',
\	'description'	=> 'Descripción de la página para meta etiqueta de descripción',
\	'author'		=> 'Autor del sitio',
\	'itemprop_name'	=> 'Título para schema.org',
\	'itemprop_desc' 	=> 'Descripción para schema.org',
\	'itemprop_image'	=> 'img/og-facebook.png',
\	'creation_date' 	=> '',
\	'revised_date'	=> ''
\);`

En functions.php edita la ruta de las imágenes en 

`$headers_static = array(
	'favicon'		=> 'img/favicon.png',
	'appicon'		=> 'img/favicon.png'
);`