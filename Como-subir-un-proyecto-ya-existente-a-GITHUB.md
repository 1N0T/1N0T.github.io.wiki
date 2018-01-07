![logo](https://raw.github.com/1N0T/images/master/global/1N0T.png)
# Como subir un proyecto ya existente a GITHUB.
A menudo nos encontramos que hemos estando trabajando en una prueba de concepto, que pensábamos que no iba a llegar a nada interesante, pero de forma milagrosa, tras haber dedicado seguramente más horas de las que creemos, pensamos que podría resultar de interés para alguien más.

¿Que tenemos que hacer para subirlo a nuestra cuenta de **GitHub**?
* Creamos un nuevo proyecto den GitHub. Es recomendable añadir los ficheros de **licencia** y de **readme**
* Abrimos una consola de comandos en nuestro equipo. 
* Nos colocamos en el directorio raiz de nuestro proyecto.
* Con nuestro editor favorito, creamos el fichero **.gitignore** para indicar cuales son los ficheros que no tiene sentido que se guarden en el repositorio. Podemos encontrar una nutrida colección de plantillas  [aquí](https://github.com/github/gitignore) (seguro que encontramos una que se ajuste a nuestras necesidades).
* Posterirormente ejecutamos los siguientes comandos:
 
  `git init`

  `git add .`

  `git commit -m "Commit inicial"`

  `git config user.name "MiUsuario"`

  `git commit -m "Commit inicial"`

  `git remote add origin https://github.com/MiUsuario/MiProyecto.git`

  `git pull https://github.com/MiUsuario/MiProyecto.git master`

  `git push -u origin master`

  `git rm -r --cached MiCarpetaInnecesaria`

  `git commit -m "Excluir ficheros innecesarios"`

  `git push -u origin master`



