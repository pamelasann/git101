# Git101

## Crea tu primer GitHub Repository

Objectivo: Crear un repositorio de GitHub y agregar tu primer commit.

## Pasos

1. Crea una carpeta para tu proyecto
```
mkdir mi-repo
cd mi-repo
```

2. Crea un archivo
```
echo "# Mi repo" > README.md
```

3. Inicializa el repositorio de Git
```
git init
```

4. Verifica el estado de tu repositorio
```
git status
```
Verás que README.md aparece como un archivo sin rastrear.

5. Agrega el archivo al staging
```
git add README.md
```
También puedes usar `git add .` para agregar *todos los archivos modificados*.

6. Haz tu primer commit
```
git commit -m "Initial commit"
```

7. Crea un repositorio en GitHub
* Ve a [github.com](https://github.com/) e inicia sesión
* Haz clic en New repository
* Ponle un nombre, por ejemplo `mi-repo`
* Haz clic en Create repository

8. Conecta tu repositorio local con GitHub
```
git remote add origin <url>
```

9. Sube tu commit a GitHub
```
git push origin main
```

10. Verifica en GitHub
Deberás ver tu README.md en tu repositorio de GitHub.
