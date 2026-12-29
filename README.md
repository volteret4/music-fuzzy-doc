# music-fuzzy-doc

Documentación de [music-fuzzy](https://github.com/volteret4/mfuz), la aplicación de escritorio para explorar tu colección de música.

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/otras/)

## Instalación

Necesitas [Hugo](https://gohugo.io/) en su edición extendida. El tema es un submódulo.

```bash
git clone --recurse-submodules https://github.com/volteret4/music-fuzzy-doc.git && cd music-fuzzy-doc
```

```bash
hugo server
```

Se abre en <http://localhost:1313> (con la ruta que tenga `baseURL`).

## Uso

**Versión pública:** <https://volteret4.github.io/music-fuzzy-doc/>.

- [Instalación](https://volteret4.github.io/music-fuzzy-doc/instalacion/), con las claves de cada servicio.
- [Aplicación](https://volteret4.github.io/music-fuzzy-doc/aplicacion/): qué hace cada pestaña, con capturas.

Cada página es un Markdown en `content/`. Al subir a `main`, GitHub Actions publica la web.
