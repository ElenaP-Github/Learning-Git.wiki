**Git -- version **( dobles -- continua con una palabra)
Git -v              ( una - lleva la letra inicial)
Git help (te enseña comandps comunes)
Git help commit (te abre abre una pagina en el buscador donde te explica como funciona el commit [git-commit(1)](file:///C:/Program%20Files/Git/mingw64/share/doc/git-doc/git-commit.html))
Q salir de los ':'
Git config --global user.email <…>
Git config --global -e para ver como está configurado la configuracion
git config --global --unset user.mail Para corregir typo en la configuracion

Git status te enseña el estado de la rama si hay commits por ejemplo Untracketed files (son los archivos que no tienen seguimiento)
Git status --short

 git config --global alias.s status --short :Como crear alias 
:wq! Para salir del editor del config

Git add . (añadir todos los ficheros que no están trackeados)
git add *.html

Git reset .DS_store ( por si no quiero añadir un fichero y lo añadí sin querer con el add .)
Git commit -m 'comentario'
Git commit -am 'comentario' 
	The command git commit -am 'comentario' is a shortcut in Git that combines two options:
		a. -a: This option automatically stages all modified and deleted files, skipping the need to use git add for these files. However, it does not stage new files that are not already tracked by Git.
		b. -m 'comentario': This option allows you to include a commit message directly in the command, in this case, 'comentario'.
git commit --amend -m 'actualizadas las instalaciones' para modificar mensaje del ultimo commit 
git commit -am 'Heroes.md: agregué Viuda Negra' 

Git log para ver el arbol de commits
git log --oneline  ver commits de forma resumida

Git checkout  --  .      Para recuperar version anterior como si fuera un control z . Funciona con los archivos con los que tiene seguimiento, para recuperar untracked file NO funcionaría
git reset --soft HEAD^  se va al commit anterior
git reset --mixed 0fb7aca
git reset --soft 0fb7aca
git reset --hard 0fb7aca

git branch -m master main cambio de nombre de master a main
git config --global init.defaultBranch  main

Como crear shortcuts

Log
git config --global alias.lg "log --graph --abbrev-commit --decorate --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all"
Status
git config --global alias.s status --short
Alternativa útil de status
git config --global alias.s status -sb

Git diff te muestra los cambios en un archivo

Git reflog explica todo lo sucedido

Git mv destruir-mundo.md savar-mundo.md cambiar nombre de fichero
Git rm salvar-mundo.md borrar fichero pero se queda en stage aún lo está manteniendo en el repositorio hay que que ejecutar:
Git reset --hard


El archivo .gitignore excluye que archivos se ven en el commit



