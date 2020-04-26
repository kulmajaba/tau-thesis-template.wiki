The purpose if the template is to act as the template as well as a usage guide of sorts. This is why `main.tex` has a lot of stuff in it, including a bunch of additional packages for specific things like maths, chemistry or software code, that you might never need in your writing.

This is why the template has an additional file called `main-min.tex`, which is a stripped-down version of the main file. It has none of the additional packages and only a minimal amount of tex files included. This means (mostly) two things:
- Your build times are faster because we're not including any useless packages, yay!
- If you need any additional packages, like that SI unit package, you're gonna have to add them yourself.

Luckily, you'll see usage examples of every package in the bigger `main.tex` and the tex files it includes, as well as how the packages are imported and configured. Just copy the things you need from there.

I recommend deleting the unused one and renaming the one you're going to use `main.tex` to avoid confusion.