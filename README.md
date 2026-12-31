[Read this page in English](README.en.md)

# Conversor de notebooks a Python

Una página web que convierte tus notebooks de Jupyter en archivos de Python.

**[Abrir el conversor](https://svn11x.github.io/convert_file/)**

![La página con el área para soltar notebooks, el botón para convertir y la lista de resultados.](docs/images/capture-page.es.svg)

## La idea en un minuto

Probaste un análisis en un notebook y ahora necesitas el código en un archivo normal de Python. Copiar celda por celda es lento.

Con la página lo haces de una vez:

1. **📂 Carga.** Arrastra uno o varios archivos `.ipynb`.
2. **🔁 Convierte.** Pulsa **Convertir archivos**.
3. **⬇️ Recibe.** Se descarga un archivo `.py` por cada notebook.

## Palabras que vas a encontrar

| Palabra | Qué significa |
| --- | --- |
| Notebook | Un documento de Jupyter que mezcla texto y código. |
| Celda | Cada bloque del notebook. |
| Comentario | Una línea que Python no ejecuta. Empieza con `#`. |

## Inicio rápido

Para usarlo basta con [abrir la página](https://svn11x.github.io/convert_file/). No instalas nada.

Para tener tu copia necesitas [Git](https://git-scm.com/downloads), que descarga el proyecto. Escribe esto en una terminal, la ventana donde se dan órdenes con texto:

```bash
git clone https://github.com/SVN11X/convert_file
cd convert_file
```

Después abre `index.html` en el navegador. Funciona sin conexión a internet. Si conviertes varios archivos, el navegador puede pedirte permiso para descargarlos.

## Un paso más: qué pasa por dentro

![La página lee el notebook, deja el código igual, convierte el texto en comentarios y descarga un archivo de Python.](docs/images/how-it-works.es.svg)

Todo ocurre en tu navegador, así que tus archivos no se envían a ninguna parte. El código queda igual. Cada línea de texto recibe un `#` delante. Los resultados de las celdas no se copian.

Ten en cuenta que las órdenes propias de Jupyter, como las que empiezan con `%` o `!`, también se copian tal cual. Python no las entiende, así que revisa el archivo antes de ejecutarlo.

## Para profundizar

| Si quieres | Lee |
| --- | --- |
| Ver cómo se convierte | [index.html](index.html) |

## Contribuir

Puedes abrir un issue, que es un aviso o una pregunta en GitHub, o proponer un cambio.

## Licencia

Todavía no se ha elegido una licencia. Mientras tanto, los derechos son del autor.
