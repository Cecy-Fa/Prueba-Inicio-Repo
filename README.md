# Prueba-Inicio-Repo

Asi armamos un repositorio

## Comienzo del README

Hemos comenzado con el repositorio, les voy a dejar los comandos que utilice: br>

* Vimos como he creado el repositorio en la nube de GitHub.

* Es importante saber que antes de todo esto se debe tener todos los pasos de ingreso y de seguridad.

* Cuando hablo de seguridad y de conectibilidad se trata de la SSH, es la clave pública y privada.

* Copiamos el enlace SSH.

* Abrimos la terminal de GIT Bash como administrador.

* Ingresamos a l área de trabajo donde queremos agregar el repo.

* Yo ingrese a la carpeta Documents.

```sh
    cd Documents
    mkdir Proyectos
    cd Proyectos
    git clone git@github.com:Cecy-Fa/Prueba-Inicio-Repo.git
    cd Prueba-Inicio-Repo
    git pull origin main
    git fetch
    git status #On branch main #Your branch is up to date with 'origin/main'.
    touch README .md #Creamos el redme
    git add .
    git commit -m"Creamos el reame.md"
    git status
    git push origin main
```

## Agregamos este trabajo en el readme online

< ¿Cómo hacemos esto?

Ingresamos al repositorio y luego solo presionamos punto br>

 ```sh
    code .
```

Ingresamos todo esta información y terminamos.
