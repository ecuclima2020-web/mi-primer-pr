# mi-primer-pr

Repositorio de práctica para aprender el flujo de Pull Requests en GitHub.

## ¿Qué es un Pull Request?

Un Pull Request (PR) es una propuesta de cambio en un repositorio. Permite revisar, comentar y aprobar código antes de integrarlo a la rama principal.

## Flujo básico

1. Crea una rama a partir de `main`
2. Realiza tus cambios y haz commit
3. Abre un Pull Request hacia `main`
4. Espera la revisión y aprobación
5. Haz merge

## Comandos útiles

```bash
git checkout -b nombre-de-rama   # crear rama
git add .                        # preparar cambios
git commit -m "mensaje"          # guardar cambios
git push origin nombre-de-rama   # subir rama
gh pr create                     # abrir PR desde la terminal
```
