### GIT

Personal Data

Ruta /d/AWS/git

Crear repositorio

	git init

Ver variables del config

    git config --list

Ver variables del config y su ubicacion

    git config --list --show-origin
	
Configurar usuario y email

	git config --global user.email "fpelaezt@gmail.com"
	git config --global user.name "Fernando Pelaez T"
	
Ver archivo de configuración

    cat /c/Users/Usuario/.git/config

Clonar repositorio remoto

    git clone https://github.com/fpelaezt/devops.wiki.git

Descargar últimos cambios del remoto

    git pull
	
Publicar últimos cambios locales en el remoto

	git push

Ver estado

    git status

Ver versión de git

    git --version
	
Remover repositorio local

    rm -rf .git
	
Ayuda git

    git help
	
Ver nombre de repositorio remoto

    git remote -v

Adicionar cambios

    git add file
	
Hacer commit

    git commit -m "comentario"

Ver log de cambios
    
    git log
    git log --pretty=oneline
 
Actualizar local a la última versión guardada en el repositorio
    
    git checkout HEAD filename

Actualizar local a una versión especifica    
    
    git checkout 55df4c2 filename
    
---
#### Documentación
  * [Referencia visual](https://marklodato.github.io/visual-git-guide/index-es.html)