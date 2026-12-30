[Lee esta página en español](README.md)

# Notebook to Python converter

A web page that turns your Jupyter notebooks into Python files.

**[Open the converter](https://svn11x.github.io/convert_file/)**

![The page with the area to drop notebooks, the button to convert and the list of results.](docs/images/capture-page.en.svg)

## The idea in one minute

You tried an analysis in a notebook and now you need the code in a plain Python file. Copying cell by cell is slow.

With the page you do it in one go:

1. **📂 Load.** Drop one or several `.ipynb` files.
2. **🔁 Convert.** Press **Convertir archivos**.
3. **⬇️ Receive.** One `.py` file is downloaded for each notebook.

## Words you will find

| Word | What it means |
| --- | --- |
| Notebook | A Jupyter document that mixes text and code. |
| Cell | Each block of the notebook. |
| Comment | A line that Python does not run. It starts with `#`. |

## Quick start

To use it, just [open the page](https://svn11x.github.io/convert_file/). You install nothing. The page is in Spanish.

For your own copy you need [Git](https://git-scm.com/downloads), which downloads the project. Type this in a terminal, the window where you give orders with text:

```bash
git clone https://github.com/SVN11X/convert_file
cd convert_file
```

Then open `index.html` in the browser. It works without an internet connection. If you convert several files, the browser may ask you for permission to download them.

## One step further: what happens inside

![The page reads the notebook, keeps the code, turns the text into comments and downloads a Python file.](docs/images/how-it-works.en.svg)

Everything happens in your browser, so your files are not sent anywhere. The code stays the same. Each line of text gets a `#` in front. The outputs of the cells are not copied.

Keep in mind that the commands of Jupyter itself, such as those starting with `%` or `!`, are also copied as they are. Python does not understand them, so check the file before you run it.

## Go deeper

| If you want to | Read |
| --- | --- |
| See how it converts | [index.html](index.html) |

## Contributing

You can open an issue, which is a report or a question on GitHub, or propose a change.

## License

No license was chosen yet. Until then, the rights stay with the author.
