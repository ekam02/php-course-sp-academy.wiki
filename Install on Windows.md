# Instalación en Windows

La manera más fácil de instalar PHP es mediante la instalación del paquete
_XAMPP_ desde la [web oficial](https://www.apachefriends.org/es/index.html).

## *Instalación manual*

Para lograr la instalación del interprete en windows, descargue la utilidad
_Visual C++ Redistributable_ <small>(vc_redist)</small> de Microsoft,
correspondientes a la arquitectura del sistema operativo, desde la
[página oficial](https://docs.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170).

<img src="./img/vcredist 2021-12-28_155010.png" alt="Página oficial del proyecto vc_redist." />

Instale la utilidad `vc_redist` en el equipo.

<img src="./img/vcredist 2021-12-28_155141.png" alt="Instalación de la utilidad vc_redist." />

<img src="./img/vcredist 2021-12-28_155149.png" alt="Instalación de la utilidad vc_redist." />

Es posible que requiera reiniciar el equipo.

<img src="./img/vcredist 2021-12-28_155231.png" alt="Solicitud de reinicio." />

Descargue los binarios del proyecto PHP, correspondientes a la arquitectura del
sistema operativo, desde la [página oficial](https://www.php.net/downloads.php).

<img src="./img/Instalación de PHP 2021-12-28_151735.png" alt="Página oficial del proyecto PHP." />

<img src="./img/Instalación de PHP 2021-12-28_151922.png" alt="Selección de binarios para arquitectura x64." />

Descomprima los binarios en un directorio que se ubique en el disco principal
donde está alojado el sistema operativo; para este caso se trata del disco
local `C:`.

<img src="./img/Instalación de PHP 2021-12-28_152048.png" alt="Directorio ubicado en el disco principal." />

Agregue la ruta en la variable de entorno `Path` del sistema operativo.

<img src="./img/Instalación de PHP 2021-12-28_152229.png" alt="Propiedades del sistema." />

<img src="./img/Instalación de PHP 2021-12-28_152325.png" alt="Variables de entorno." />

<img src="./img/Instalación de PHP 2021-12-28_152416.png" alt="Editor variable PATH." />

Compruebe que el sistema reconoce el interprete de PHP con el comando `php -v`
o `php --version`.

<img src="./img/Instalación de PHP 2021-12-28_160449.png" alt="Editor variable PATH." />