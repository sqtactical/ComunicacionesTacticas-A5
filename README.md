# Comunicaciones tácticas: Cómo no morir en el intento

Guía de radio para airsoft en castellano, de lo básico a lo avanzado, en formato **A5** para imprimir y llevar al campo. 88 páginas, gratis. Versión 1.4, diciembre de 2026. Por [@sqtactical](https://github.com/sqtactical).

![Las cuatro portadas: multicam, boscoso, desierto y urbano](img/portadas.png)

## Descargar

| Portada | Guía A5 | Cuadernillo A4 para imprimir |
|---|---|---|
| **Multicam** | [PDF](pdf/ComunicacionesTacticas_multicam.pdf) | [PDF](pdf/ComunicacionesTacticas_cuadernillo_multicam.pdf) |
| **Boscoso** | [PDF](pdf/ComunicacionesTacticas_boscoso.pdf) | [PDF](pdf/ComunicacionesTacticas_cuadernillo_boscoso.pdf) |
| **Desierto** | [PDF](pdf/ComunicacionesTacticas_desierto.pdf) | [PDF](pdf/ComunicacionesTacticas_cuadernillo_desierto.pdf) |
| **Urbano** | [PDF](pdf/ComunicacionesTacticas_urbano.pdf) | [PDF](pdf/ComunicacionesTacticas_cuadernillo_urbano.pdf) |

El contenido es el mismo en las cuatro; solo cambia la portada.

**Fichas y chuletas sueltas:** [A6](pdf/ComunicacionesTacticas_fichas_A6.pdf) (una hoja A4) · [A5](pdf/ComunicacionesTacticas_fichas_A5.pdf) (dos hojas A4)

### Cómo imprimir

Siempre a doble cara y al 100 %, sin «ajustar a la página».

| Archivo | Hojas A4 | Voltear por el borde | Después |
|---|---|---|---|
| Cuadernillo | 22 | corto | Dobla por la mitad y grapa |
| Fichas A6 | 1 | largo | Corta en cuatro tarjetas, o dobla dos veces y corta el pliegue de arriba para hacer un librito |
| Fichas A5 | 2 | corto | Corta por la mitad |

Una vez rellenas, las fichas son información sensible: que no caigan en manos del enemigo.

## Qué trae

- **La radio:** PMR446, subtonos, primeros pasos, Baofeng y la ley, licencia de radioaficionado, modelos y precios, firmwares (Quansheng y DMR).
- **Montaje:** dónde llevarla, fundas, antena con BNC, pinganillos, cascos y conectores.
- **Hablar:** estructura de una llamada, *prowords*, indicativos, mapa y rumbo, contacto, SALUTE, bajas y órdenes.
- **Organizar:** plan de canales, PACE, señales de mano, briefing y averías en partida.
- **Medio y avanzado:** relé, escucha, códigos, Meshtastic, antenas, DMR y ATAK.
- **Fichas, chuletas y glosario.**

Cada página indica su nivel: básico, medio o avanzado.

![Páginas de ejemplo](img/paginas.png)

## Antes de usarla

- **La ley:** la guía está pensada para España. Sin licencia, usa una PMR446 homologada. Las radios de tipo Baofeng no son legales en esos canales, y en otras frecuencias exigen licencia. Esto no es asesoramiento legal.
- **Seguridad real:** ninguna regla de la guía está por encima de las normas del campo y del organizador.
- **Precios y firmwares:** son de diciembre de 2026 y cambian rápido. Compruébalos antes de comprar o instalar nada.
- **Marcas:** los nombres de radios y programas pertenecen a sus dueños. La guía no tiene relación con ellos. El camuflaje «multicam» es un dibujo propio, no el patrón comercial.

¿Has visto un error o echas algo en falta? Abre un [*issue*](../../issues).

## Compilar

Con **XeLaTeX**, dos pasadas, a partir de `ComunicacionesTacticas_multicam.tex` (o `_boscoso`, `_desierto`, `_urbano`). La estructura y el resto de archivos se explican en [LEEME.txt](LEEME.txt).

Los PDF usan fuentes libres incluidas en TeX Live y Overleaf: IBM Plex Sans Condensed, EB Garamond, Roboto Condensed e Inconsolata. Si tienes Bahnschrift, Minion Pro, Impact y Consolas, ponlas en una carpeta `fuentes/` y se usarán solas. Son comerciales: no subas esa carpeta.

## Licencia

- **Código LaTeX** (estilo, macros, plantillas y archivos `.tex`): [AGPL-3.0](LICENSE).
- **Contenido** (textos, imágenes y PDF): [CC BY-NC-SA 4.0](LICENSE-CONTENIDO). Puedes compartirlo y adaptarlo sin fines comerciales, citando la fuente y con la misma licencia. **El uso comercial de los textos queda reservado al autor**, que puede venderlos o autorizarlo aparte: si te interesa, abre un *issue*.

Los archivos de `secciones/` llevan las dos: el código, AGPL; el texto que contienen, CC BY-NC-SA.

La maquetación se basa en la [edición A5 de GhostNet](https://github.com/sqtactical/GhostNet-A5), adaptación de [GhostNet](https://github.com/s2underground/GhostNet) (© 2024 S2 Underground, CC BY-NC-SA 4.0). El proyecto no está afiliado a S2 Underground ni respaldado por ellos.
