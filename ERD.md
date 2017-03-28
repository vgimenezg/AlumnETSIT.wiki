## Instalación
La documentación de la herramienta se encuentra en [este enlace](https://github.com/BurntSushi/erd) e incluye una **nota para OSX**.
A continuación una pequeña guía sobre como instalarla.

* Instalar Haskell desde [aquí](https://www.haskell.org/platform/).
* Instalar GraphViz desde [aquí](http://www.graphviz.org/Download..php).
* _En Windows:_ Añadir C:\Program Files (x86)\Graphviz2.38\bin a la variable de entorno **PATH**.
* `$ cabal update` actualiza el catálogo Hackage.
* En cualquier carpeta (fuera del repositorio del proyecto) `$ git clone git://github.com/BurntSushi/erd`
* `$ cd erd` las operaciones configure y build deben hacerse en el directorio del repositorio.
* `$ cabal install parsec` (dependencia)
* `$ cabal install graphviz` (dependencia)
* `$ cabal configure`
* `$ cabal build`

La instalación genera un ejecutable _erd.exe_ (Windows) en ./dist/build/erd que se utiliza para generar diagramas.

## Uso
Una vez generado el ejecutable _erd.exe_ y dado un archivo fuente _input.erd_:
`$ erd.exe -i input.er -o output.pdf`
genera un PDF con el diagrama entidad relación.