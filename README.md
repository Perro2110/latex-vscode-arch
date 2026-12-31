# LaTeX in VS Code on Arch Linux

How to write LaTeX in Visual Studio Code on Arch Linux, with the LaTeX Workshop extension.

## 1. Install TeX Live

```bash
sudo pacman -S texlive
```

## 2. Install LaTeX Workshop

From the terminal:

```bash
code --install-extension James-Yu.latex-workshop
```

Or from VS Code: open Extensions (`Ctrl+Shift+X`), search for "LaTeX Workshop" and install it. Its icon appears in the side bar.

## 3. Write

1. Create a file ending in `.tex`.
2. Write your document.
3. Compile it and open the preview with the commands in the LaTeX Workshop panel.

The extension also gives you autocompletion and error messages.

## Settings

Open File > Preferences > Settings and search for "LaTeX Workshop". There you can choose the default compiler, where the PDF goes and which features are on.
