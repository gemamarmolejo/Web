# Cómo contribuir

## Una rama por cambio

Crea una rama desde `main` para cada cambio, con:

```sh
git switch -c nombre-del-cambio
```

## Mensajes de commit

- Un resumen en imperativo, de 50 caracteres como mucho, con un prefijo: `feat:` si es algo nuevo, `fix:` si corrige un error y `docs:` si toca la documentación.
- Una línea en blanco.
- Un cuerpo que explique por qué se hace.

## Integrar y publicar

Fusiona la rama en `main` con `git merge`, publica con `git push` y borra la rama.

## Pull requests
Envía tu rama con git push -u origin rama, abre una pull request en GitHub y pide una revisión.
Se fusiona cuando está aprobada.
