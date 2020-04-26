To start creating LaTeX documents using this template, you'll need at least a TeX distribution (which compiles the PDF) and an editor (which can be LaTeX-specific, a simple text editor or a code editor).

There are different ways to compile the PDF, using a command prompt or a terminal, dedicated software or having the editor do it for you. Some of these use latexmk which requires Perl (already installed if you have Unix or macOS)

## Windows

If you're using latexmk to compile, install Perl: https://www.perl.org/get.html

You can verify that Perl is correctly installed by typing `perl -v` in a command prompt or terminal.

Your options are TeX Live and MikTeX, the biggest difference is TeX Live downloads every package during install (which is a lot) and MikTeX installs the on the fly as needed. For this guide, we're going to use MikTeX.

Install the latest MikTeX version: https://miktex.org/

Run the MikTeX console once as administrator, make sure "install packages on the fly" is selected if you want that behaviour.

## macOS

If you're using latexmk to compile, verify that Perl is installed: `perl -v`

Advanced users might want to look at distribution options, but MacTeX is solid: http://www.tug.org/mactex/

## Troubleshooting

A somewhat common error is something like "Package ifluatex: Name clash, \ifluatex is already defined." This usually means there are two installations of the package somewhere. Potential fixes:
* Ensure only one installation of the TeX distribution exists (might require a reinstall of your current distribution)
* Start MikTeX console (or similar programs) in administrator mode once
* On Windows, it might be possible that installing MikTeX or a similar distribution for the current user only could cause this. Reinstalling the distribution for all users can fix this, but the whole issue is unconfirmed. 