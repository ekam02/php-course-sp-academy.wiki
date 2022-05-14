# Creando documentos PHP válidos

Use un editor de texto plano de su preferencia para crear un nuevo documento
PHP válido; tenga en cuenta que todo documento deberá iniciar con el prefijo
(apertura de bloque) `<?php`. A menos que esté trabajando sobre documentos HTML
deberá finalizar la sección correspondiente a PHP con el sufijo (cierre de
bloque) `?>`.

Cree un documento php con el nombre `index.php` y guarde el siguiente bloque de
código en su interior; para mostrar información del intérprete PHP desde un
navegador. Por convención lo servidores web esperan interpretar un archivo
nombrado *«index»*.

``` php
<?php
phpinfo();
```

Si está usando el sistema operativo Windows con XAMPP ubique el archivo en la
ruta `C:\xampp\htdocs\`; si por el contrario está usando una distribución Linux
ubique el archivo en la ruta `/var/www/html/`. Para ambos casos abra un
navegador y escriba en la barra de navegación la siguiente URL
`http://localhost`. Si usa WSL use el comando `sudo /etc/init.d/apache2 start`
para iniciar el servidor de Apache.

<img src="./img/localhost 2021-12-29_201225.png" alt="Ingreso a la consola interactiva." />
