I encourage users to suggest their own tips and tricks for their specific editors, feel free to open an issue or contribute directly. They will be added here.

## Visual Studio Code

### LaTeX Workshop

VS Code is the author's choice for editing LaTeX documents. An essential tool (in my opinion) is the [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) extension, which you can install in VS Code directly. The extension allows building the project directly in VS Code and previewing the PDF next to the plain text.

To build the document with LaTeX Workshop, you can press Ctrl+Alt+B (Cmd+Alt+B), or from the left sidebar, go to the extension and click on a recipe. You can also use Ctrl+Shift+P to access the command palette and do the same actions from there.

The LaTeX Workshop can be configured in different ways and you can find out more on their GitHub page. One of the most useful changes for this template is defining watch folders. By default, the extension watches main.tex and rebuilds the document whenever the file is changed, but you can add the rest of your .tex files to the watchlist as well so that the rebuild starts any time you change any of your .tex files.

1. Create a folder (in your project folder) called `.vscode`
2. Create a file in that folder called `settings.json`
3. Paste the following bit:
```json
{
  "latex-workshop.latex.texDirs": ["tex"]
}
```

Save the file and now LaTeX workshop watches the files inside the tex folder.