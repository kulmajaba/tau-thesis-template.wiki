Code listings in the document are currently handled by the listings package, which is imperfect to say the least. The package cannot handle any accents including nordic letters (e.g. ä, ö).

A common fix is to replace the letter ä with a and umlaut and do the same for all of them, but this actually causes a severe issue where the hack is used in the entire document, replacing all special caharacters. Don't do it.

Other options that exist in the LaTeX space require a lot more setup, so for now a workaround has been employed. Any comments in the code (denoted by `//` in many languages) are escaped back to latex, allowing nordic letters in them. The code itself is not, so special characters inside the code will cause an error during build. The workaround:

```latex
\usepackage{listings}
\lstset{texcl=true, captionpos=b, commentstyle=\tt}
```

[Issue #7](https://github.com/kulmajaba/tau-thesis-template/issues/7) tracks the process of replacing the listings package with something more modern.