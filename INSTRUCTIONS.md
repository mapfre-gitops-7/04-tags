# Instrucciones del Laboratorio 04

> Guía breve de los ejercicios que realizarás en el laboratorio interactivo
> de Tags y versionado con Git.

## Ejercicio 1: Tags ligeros

Aprenderás a crear tags ligeros con `git tag <nombre>` y a listar los
tags existentes. Los tags ligeros son simples punteros a commits, sin
información adicional.

## Ejercicio 2: Explorar tags

Usarás `git tag`, `git tag -n1`, `git show <tag>` y `git log --decorate`
para inspeccionar los tags y ver cómo se relacionan con los commits.

## Ejercicio 3: Tags anotados

Crearás tags anotados con `git tag -a <nombre> -m "<mensaje>"`, que
incluyen autor, fecha y mensaje descriptivo. Son la forma recomendada
para marcar releases oficiales.

## Ejercicio 4: Versionado semántico

Aplicarás la convención SemVer (MAJOR.MINOR.PATCH) creando tags de
versiones sucesivas: patch, minor y major bumps.

## Ejercicio 5: Push de tags al remoto

Subirás tus tags a GitHub con `git push --tags` y verificarás que
llegaron correctamente usando la API de GitHub.

## Ejercicio 6: Gestión avanzada

Practicarás:
- Crear tags sobre commits anteriores usando su hash
- Borrar tags tanto en local (`git tag -d`) como en remoto (`git push origin :refs/tags/...`)
- Hacer checkout a un tag y entender el estado "detached HEAD"

---

> 💡 No necesitas seguir estas instrucciones manualmente. El laboratorio
> interactivo (`04-tags.py`) te guiará paso a paso.
