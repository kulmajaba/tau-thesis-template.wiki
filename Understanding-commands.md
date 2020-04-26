You'll likely end up writing some bundle of the same stuff over and over again, like units, figure definitions etc. You might want to make your life easier by defining some commands for yourself. For example, is you constantly need to type a specific unit, with the siunitx package you need to enter the environment and the use the unit:

```latex
\si{\degree}
```

You can define a command `\degree` that does that for you whenever you use it:

```latex
\newcommand{\degree}{\si{\degree}}
```

The command needs to be defined *after* the package is initialized in main.tex.

You can also defined more complex commands with parameters, for example for figures:

```latex
\newcommand{\quickfig}[3]{ % 3 parameters, no default values given
    \begin{figure}
        \centering
            \includegraphics[width=0.8\textwidth]{#1} % parameter 1 is path to the image
        \caption{#2} % parameter 2 is the image
        \label{#3} % parameter 3 is the label
    \end{figure}
}
```

Usage:

```latex
\quickfig{figures/bad-example.jpg}{This is an example.}{fig:test}
```

