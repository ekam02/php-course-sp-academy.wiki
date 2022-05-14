# Instalación en Ubuntu

Para instalar versiones más reciente de PHP en una distribución Linux (Ubuntu)
se recomienda agregar el repositorio al administrador de paquetes. Para esto
escriba el siguiente comando en su terminal.

``` bash
sudo add-apt-repository ppa:ondrej/php
```

Luego, será necesario actualizar los repositorios del sistema con el siguiente
comando.

``` bash
sudo apt update
```

Opcionalmente, actualice las herramientas del sistema con el siguiente comando.

``` bash
sudo apt upgrade
```

Para instalar el intérprete lance el siguiente comando `sudo apt install php`
sobre la terminal; es posible especificar la versión del interprete agregándola
luego del argumento `php` por ejemplo:

``` bash
sudo apt install php8.0
```

``` bash
sudo apt install php7.1
```

El servidor HTTP *Apache* puede requerir para la interpretación correcta de los
documentos PHP la librería `libapache2-mod-php`. Para instalarla use el
siguiente comando:

``` bash
sudo apt install libapache2-mod-php8.0
```

## *Configuración Apache*

El servidor http *Apache* solo puede estar asociado un interprete de PHP; por
lo que es necesario habilitar y deshabilitar los interpretes según la
necesidad. Para deshabilitar una versión use el comando `sudo a2dismod php8.0`.
Para habilitar una versión use el comando `sudo a2enmod php8.0`. Una vez
aplicados los cambios será necesario reiniciar el servicio de Apache, usando el
comando `sudo systemctl restart apache2`.