# Mi web

Web estática publicada con Git y Alwaysdata. Cada `push` a `main` actualiza la página publicada.

## Clonar la web

Con el alias `alwaysdata` de `~/.ssh/config`:

```sh
git clone alwaysdata:repos/web.git
```
Para obtener una copia local del proyecto desde GitHub, ejecuta:

```bash
git clone git@github.com:gemamarmolejo/web.git
## Configurar Git

Pon tu nombre y tu correo en tu copia, con:

```sh
git config user.name "Tu nombre"
git config user.email "tu@example.com"
```
Antes de utilizar la autenticación SSH, registra tu clave pública en GitHub, en Settings → SSH and GPG keys → New SSH key.

## Publicar

Cada `git push` a `main` publica la web.

Antes de colaborar, lee `CONTRIBUTING.md`.

