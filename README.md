# 04 - Tags: Versionado con Git

> 🎓 Repositorio de práctica para el **Laboratorio Interactivo 04: Tags**.
> Pertenece a la organización [`mapfre-gitops-7`](https://github.com/mapfre-gitops-7).

Este repositorio es una **plantilla** (template). El laboratorio interactivo
creará automáticamente una copia personal para cada alumno.

**No edites este repositorio directamente.** Tu copia personal se llamará
`04-tags-<tu-usuario>`.

## Comandos que practicarás

| Comando | Acción |
|---------|--------|
| `git tag <nombre>` | Crear un tag ligero |
| `git tag -a <n> -m "<m>"` | Crear un tag anotado con mensaje |
| `git tag` | Listar todos los tags |
| `git tag -n1` | Listar tags con sus mensajes |
| `git show <tag>` | Ver detalle de un tag |
| `git push --tags` | Subir todos los tags al remoto |
| `git push origin <tag>` | Subir un tag específico |
| `git tag -a <n> <hash> -m "<m>"` | Etiquetar un commit anterior |
| `git tag -d <nombre>` | Borrar tag local |
| `git push origin :refs/tags/<n>` | Borrar tag remoto |
| `git checkout <tag>` | Explorar código en un tag (detached HEAD) |

## Conceptos que aprenderás

| Concepto | Descripción |
|----------|-------------|
| Tag ligero (lightweight) | Puntero simple a un commit, sin metadatos |
| Tag anotado (annotated) | Tag con autor, fecha y mensaje — recomendado para releases |
| Versionado semántico (SemVer) | Convención MAJOR.MINOR.PATCH para nombrar versiones |
| Detached HEAD | Estado al hacer checkout a un tag (no estás en rama) |
| Tags "pegajosos" | Los tags son difíciles de borrar en entornos distribuidos |
| Push de tags | Los tags no se suben automáticamente con `git push` |

## Archivos del repositorio

| Archivo | Propósito |
|---------|-----------|
| `README.md` | Este archivo — descripción del lab |
| `INSTRUCTIONS.md` | Guía breve de los ejercicios |
| `notas.txt` | Archivo de ejemplo para practicar operaciones Git |

## Cómo usar

No necesitas hacer nada manualmente con este repositorio. Ejecuta el
laboratorio interactivo y él se encargará de todo:

```bash
python3 04-tags.py
```

> ⚠️ Este repositorio es una plantilla. Si lo estás viendo directamente
> en GitHub, probablemente necesitas ejecutar el laboratorio interactivo
> para obtener tu copia personal.
