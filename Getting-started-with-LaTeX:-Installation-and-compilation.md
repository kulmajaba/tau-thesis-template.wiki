The easiest way to get started with the template is to use an online editor like [Overleaf](https://www.overleaf.com/), but installing the LaTeX environment locally has some benefits (you can deal with backups and version history however you like, no need for internet connection).

To start creating documents using this template, you'll need at least a TeX distribution (which compiles the PDF) and an editor (which can be LaTeX-specific, a simple text editor or a code editor).

There are different ways to compile the PDF, using a command prompt or a terminal, dedicated software or having the editor do it for you. Some of these use latexmk which requires Perl (already installed if you have Unix or macOS)

There are also different editors and everyone has their preference. Your editor choice will also affect how you compile the project. More on the subject in [Editors](#editors)

## Installation

### Windows

If you're using latexmk to compile, install Perl: https://www.perl.org/get.html

You can verify that Perl is correctly installed by typing `perl -v` in a command prompt or terminal.

Your options are TeX Live and MikTeX, the biggest difference is TeX Live downloads every package during install (which is a lot) and MikTeX installs the on the fly as needed. For this guide, we're going to use MikTeX.

Install the latest MikTeX version: https://miktex.org/

Run the MikTeX console once as administrator, make sure "install packages on the fly" is selected if you want that behaviour.

### macOS

If you're using latexmk to compile, verify that Perl is installed: `perl -v`

Advanced users might want to look at distribution options, but if you just want to start writing, MacTeX is solid: http://www.tug.org/mactex/

## Editors

There are (mostly) three types, TeX- or LaTeX-specific editors, plain text editors and more extensive text or code editors. Depending on which editor you choose, how you compile the document will be different.

TeX-specific:
* TeXworks, bundled with MikTeX. Plain text editor with LaTeX building tools but limited customizability.
* Texmaker, a more extensive editor with limited syntax highlighting, PDF preview and more customization options.

Code and text editors:
* Sublime text, an extensible editor with a lot of capability. Syntax highlighting is available and some LaTeX tools exist for better workflow, such as LaTeXTools
* Visual Studio Code, an extensible editor, again with a lot of capability. Syntax highlighting is available and extensions such as the LaTeX workshop exist to help with the workflow. The author's weapon of choice.

## Compiling the document

If you have an editor that has built-in compiling tools, you can likely work with those. `latexmk` should work everywhere, and you can always define your own recipe.

Compiling from the command line:
 1. `pdflatex main.tex`
 2. `makeindex main.tex`
 3. `biber main`
 4. `pdflatex main.tex`
 5. `pdflatex main.tex`

The difference to most build recipes is this template uses biber (with BibLatex) instead of BibTeX.

## Troubleshooting

A somewhat common error is something like "Package ifluatex: Name clash, \ifluatex is already defined." This usually means there are two installations of the package somewhere. Potential fixes:
* Ensure only one installation of the TeX distribution exists (might require a reinstall of your current distribution)
* Start MikTeX console (or similar programs) in administrator mode once
* On Windows, it might be possible that installing MikTeX or a similar distribution for the current user only could cause this. Reinstalling the distribution for all users can fix this, but the whole issue is unconfirmed. 