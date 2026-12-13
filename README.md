<h1 align="center">Dyniel</h1>

<p align="center">
  Analista de datos · adopción de IA · automatización<br>
  <sub>Medellín, Colombia</sub>
</p>

---

Construyo cosas pequeñas que resuelven problemas concretos: informes que se arman solos,
herramientas que ahorran clics y experimentos con inteligencia artificial que terminan en algo
usable. Aquí están mis dos proyectos personales, cada uno con su propio repositorio, su propia
web y su propio versionado.

## Proyectos

| Proyecto | Qué es | En línea |
|---|---|---|
| **Atenas** | Periódico diario automático en español: noticias de tecnología y ciencia redactadas con IA, con estética de diario antiguo | [blamanexd.github.io/Atenas](https://blamanexd.github.io/Atenas/) |
| **Mira** | Mira (crosshair) superpuesta para Windows: transparente, click-through y configurable | [blamanexd.github.io/Mira](https://blamanexd.github.io/Mira/) |

---

## Atenas · periódico diario automático

Un periódico en español que **se publica solo cada mañana a las 7:00 (hora de Colombia)**,
sin servidores propios ni costos mensuales. Cada edición trae una noticia principal, secciones
de tecnología y ciencia, un párrafo «por qué importa» en cada historia, una foto y el enlace a
la fuente original.

**Cómo funciona:** un flujo de GitHub Actions despierta cada día, recoge los titulares de diez
fuentes, los envía a Gemini para redactarlos en español, compone la página con Python y la
publica en GitHub Pages. Una sola edición diaria, con las últimas catorce archivadas.

**Detalles técnicos:** Python · GitHub Actions · Gemini API · GitHub Pages · HTML/CSS sin
frameworks · app Android (WebView) firmada y distribuida desde el propio sitio.

| | |
|---|---|
| **Leer** | https://blamanexd.github.io/Atenas/ |
| **Qué es y cómo funciona** | https://blamanexd.github.io/Atenas/acerca.html |
| **Código** | https://github.com/blamanexd/Atenas |
| **Versión** | 1.0 |

## Mira · mira (crosshair) para Windows

Una utilidad de escritorio que dibuja una mira sobre cualquier ventana: **transparente, que no
estorba al ratón y configurable**. Ocho formas, color neón o personalizado, tamaño, grosor,
separación, opacidad, contorno, ajuste fino del centro, selección de monitor y atajo global
**F8** para mostrarla u ocultarla.

**Cómo funciona:** una ventana Qt sin bordes, siempre encima y click-through, dibujada con
QPainter. No lee memoria de otros programas, no inyecta código y no se conecta a internet.

**Detalles técnicos:** Python · PySide6 (Qt) · APIs nativas de Windows · PyInstaller · MIT.

| | |
|---|---|
| **Página y descarga** | https://blamanexd.github.io/Mira/ |
| **Código** | https://github.com/blamanexd/Mira |
| **Versión** | 1.0 |

---

## Cómo trabajo

- **Primero que funcione, después que se vea bien.** Cada proyecto nace de una molestia real.
- **Sin dependencias innecesarias.** Páginas estáticas, planes gratuitos y código que se entiende.
- **Documentado para quien llega de nuevo**, no solo para mí: cada repositorio explica qué hace,
  cómo se usa y qué límites tiene.

<sub>Los dos proyectos son independientes entre sí: no comparten repositorio, web ni versionado.</sub>
