El desarrollo de un software y su evolución conlleva una serie de constantes cambios en el código fuente, a ello deben agregarse que múltiples desarrolladores necesitan trabajar con el mismo código fuente y realizar revisiones, correcciones y ediciones constantes.

Estas fueron algunas de las necesidades que tenia en su momento Linus Torvals al trabajar en un proyecto tan grande como lo es el kernel de Linux, proyecto de gran relevancia que actualmente consta de miles de lineas de código, un equipo de desarrollo y colaboraciones de usuarios y empresas.


## Pasos previos
Todo cambio realizado en nuestro código debe ir asociado al nombre y al correo del autor junto con una descripción de los cambios realizados en el que se esplique claramente el cambio realizado, él como lo ha hecho y lo que implica.

Como primer paso se le especifica a git nuestro nombre así como nuestro correo con los siguientes comandos:

git config --global user.name "Daniel T"
git config --global user.email danieltinizaray@gmail.com

Estos comandos no nos retornan nada.
Como funcionan los repositorios
Un repositorio es una carpeta que se puede encontrar tanto en local (una carpeta en nuestro equipo) como en un servidor remoto (repositorio publico/privado de una plataforma de desarrollo colaborativa)

![](https://github.com/daniel-alejandro-t/cfp-aa19/blob/master/github-repo-after-first-push.svg)

## Creando nuestro repositorio local
Un repositorio local es una carpeta que aloja nuestros codigo se diferencia de otras ya que contiene una carpeta oculta llamada .git en su interior.

    1. Creamos una carpeta vacia que contendra nuestro repositorio local

![](https://github.com/daniel-alejandro-t/cfp-aa19/blob/master/creancion-carpeta-local.png)


    2. Con el comando cd <ruta/de/nuestra/carpeta> le indicamos al sistema operativo en que carpeta vamos a trabajar
    3. En nuestro repositorio remoto (github, gitlab, etc) ubicamos el enlace finalizado en .git, lo copiamos y lo agregamos al final del siguiente comando:

git clone <ruta_https_terminada_en_.git>

![](https://github.com/daniel-alejandro-t/cfp-aa19/blob/master/clonando-repo-remoto-a-local.png)

Agregando nuestro repositorio remoto