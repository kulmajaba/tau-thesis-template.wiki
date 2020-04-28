I encourage users to suggest their own tips and tricks for their specific editors, feel free to open an issue or contribute directly. They will be added here.

## Visual Studio Code

A lot of customization for both VS Code and the extensions happen via settings which are applied either globally, by user or by workspace (the current project). To create workspace settings:

1. Create a folder (in your project folder) called `.vscode`
2. Create a file in that folder called `settings.json`
3. Put in curly brackets `{}` and add the settings you need inside.

### LaTeX Workshop

VS Code is the author's choice for editing LaTeX documents. An essential tool (in my opinion) is the [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) extension, which you can install in VS Code directly. The extension allows building the project directly in VS Code and previewing the PDF next to the plain text.

To build the document with LaTeX Workshop, you can press Ctrl+Alt+B (Cmd+Alt+B), or from the left sidebar, go to the extension and click on a recipe. You can also use Ctrl+Shift+P to access the command palette and do the same actions from there.

The LaTeX Workshop can be configured in different ways and you can find out more on their GitHub page.

#### Watch directories

One of the most useful changes for this template is defining watch folders. By default, the extension watches main.tex and rebuilds the document whenever the file is changed, but you can add the rest of your .tex files to the watchlist as well so that the rebuild starts any time you change any of your .tex files.

Paste the following bit to settings.json:
```json
  "latex-workshop.latex.texDirs": ["tex"],
```

Save the file and now LaTeX workshop watches the files inside the tex folder.

#### Disabling autobuild

LaTeX Workshop will try to build automatically if it notices a file has changed, but sometimes this is undesirable. To disable auto builds:

```json
"latex-workshop.latex.autoBuild.run": "never"
```

#### Aux files

LaTeX workshop creates a lot of aux files in the project folder. You can hide them from VS Code's explorer:

```json
"files.exclude": {
    "*.aux": true,
    "*.bbl": true,
    "*.bcf": true,
    "*.blg": true,
    "*.fdb_latexmk": true,
    "*.fls": true,
    "*.glg": true,
    "*.glo": true,
    "*.gls": true,
    "*.ist": true,
    "*.lof": true,
    "*.lol": true,
    "*.lot": true,
    "*.out": true,
    "*.run.xml": true,
    "*.synctex": true,
    "*.synctex(busy)": true,
    "*.synctex.gz": true,
    "*.toc": true,
    "*.xmpi":true
  },
```

"Clean up auxiliary files" is a command run from either the command palette (Ctrl+Shift+P) or via the shortcut, Ctrl+Alt+C, to clean up the folder and make sure the next build starts from scratch (important when e.g. the template is changed). You can define the filetypes to make sure all of the aux files are removed:

```json
"latex-workshop.latex.clean.fileTypes": [
    "*.aux",
    "*.bbl",
    "*.bcf",
    "*.blg",
    "*.idx",
    "*.ind",
    "*.lof",
    "*.lol",
    "*.lot",
    "*.out",
    "*.toc",
    "*.acn",
    "*.acr",
    "*.alg",
    "*.glg",
    "*.glo",
    "*.gls",
    "*.ist",
    "*.fls",
    "*.log",
    "*.fdb_latexmk",
    "*.run.xml"
  ]
```