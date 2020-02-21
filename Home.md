# Pruebas de Carga 

## Tecnologías Empleadas:
* Git
* Hub
* Selenium
* PyTest


## Scripts empleados: 

**create_repositories**


`create_repositories.sh [# de repositorios] [prefijo repositorio]`

Este script crea e inicializa un número # de repositorios git en carpetas locales, con un archivo html vacío por defecto, y posteriormente crea los repositorios asociados en github usando como estándar de nombramiento **[prefijo repositorio]_[i]** donde **i** es un número de repositorio entre **1 y [# de repositorios]**. Este script corre en paralelo.

**delete_repositories**

`delete_repositories.sh [# de repositorios] [prefijo repositorio]`

Este script elimina localmente y en github todas las carpetas asociadas los # repositorios de git presentes en la carpeta actual. Elimina todos los repositorios de nombre **[prefijo repositorio]_[i]** donde **i** es un número de repositorio entre 1 y **[# de repositorios]**. Este script corre en paralelo.

**test_install_1.py**

`pytest test_install_1.py -n=[threads] –-prefix [prefijo repositorio] –-ntests [# de repositorios]`

El script test_install1.py se corre con pytest y contiene una prueba en selenium con una instancia headless de Google Chrome para realizar la siguiente secuencia de prueba:

1.	Intentar acceder al sitio web de la app en github.
2.	Iniciar sesión con <nombre usuario> y <contraseña>
3.	Introducir en el menu de repositorios el nombre del repositorio para dar acceso (en este caso **[prefijo]_[n]** donde **n** es un número entre 1 y **[# de repositorios]**.
4.	Hacer click en el nombre completo del repostorio.
5.	Guardar los cambios para la app.

El propósito del test es probar cuántos repositorios resiste un robot git programado con probot en sus instancias de instalación. La base del archivo fue grabada en python con Selenium.

**push_changes**

`push_changes.sh [# de repositorios] [prefijo repositorio] [archivos]`

Este script copia los archivos presentes en el parámetro **[archivos]** dentro de cada una de las carpetas de los repositorios marcados como **[prefijo repositorio]_[i]** donde **i** es un número entre 0 y **[# de repositorios]**. Posteriormente marca el commit con un comentario y realiza push del mismo. Este script corre en paralelo.

**assert_issue**

`push_changes.sh [# de repositorios] [prefijo repositorio] [archivo de salida] [# de línea del issue] [texto a comparar]`

Este script realiza un ciclo por todos los repositorios de formato **[prefijo repositorio]_[i]** donde **i** es un número entre 0 y **[# de repositorios]** y recupera el texto en la línea **[# de línea del issue]**. Cada iteración cuenta si la línea recuperada contiene la cadena en [texto a comparar] y retorna un log con el número de éxitos contra el total de repositorios evaluados.
