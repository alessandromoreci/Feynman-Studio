<p align="center">
  <img src="app/icon.png" width="104" alt="Feynman Studio logo">
</p>

<h1 align="center">Feynman Studio</h1>

<p align="center">
  <b>A diagram editor for many-body physics.</b><br>
  Draw Green's functions, self-energies, phonon propagators and vertex kernels,<br>
  label them in LaTeX, and export them to TikZ, SVG, PDF or PNG.
</p>

<p align="center">
  <a href="https://feynman-studio.pages.dev/app/"><img src="https://img.shields.io/badge/Open%20the%20app-0071e3?style=for-the-badge" alt="Open the app"></a>
  &nbsp;
  <a href="https://feynman-studio.pages.dev"><img src="https://img.shields.io/badge/Website-1d1d1f?style=for-the-badge" alt="Website"></a>
  &nbsp;
  <a href="#cite-us"><img src="https://img.shields.io/badge/Cite%20us-6e6e73?style=for-the-badge" alt="Cite us"></a>
</p>

<p align="center">
  <sub>Version 3.2.2 · free, MIT licence · one HTML file · no installation, no account</sub>
</p>

<p align="center">
  <img src="docs/hero.png" width="100%" alt="Feynman Studio with the Dyson equation, the GW and Fan–Migdal self-energies, a four-point kernel, a Hartree diagram and the phonon Dyson equation">
</p>

<h3 align="center">See it in two minutes</h3>

<p align="center">
  <a href="https://feynman-studio.pages.dev/#video"><img src="docs/video.gif" width="100%" alt="Drawing GW, Fan–Migdal and the Dyson equations in Feynman Studio"></a><br>
  <sub><i>GW</i>, Fan–Migdal and the Dyson equations, sped up. <a href="https://feynman-studio.pages.dev/#video"><b>Watch the full video, with music ▸</b></a></sub>
</p>

**Contents:** [Why](#why) · [Start](#start) · [Draw](#draw) · [Library](#library) · [Export](#export) · [Style](#style) · [Projects](#projects) · [AI](#ai) · [Desktop app](#desktop-app) · [Privacy](#privacy) · [Shortcuts](#shortcuts) · [Cite us](#cite-us) · [Papers](#papers) · [Authors](#authors)

## Why

Drawing Feynman diagrams has always been harder than it should be. One diagram takes patience. The dozens that a paper on many-body theory needs, all in the same style and revised at every draft, can take days.

We tried the existing software, but none of it worked for us at this scale. So we wrote our own: an editor where you draw a diagram by hand, change it in seconds and export it ready for LaTeX.

## Start

Open **[feynman-studio.pages.dev/app](https://feynman-studio.pages.dev/app/)**, or download [`feynman_studio.html`](feynman_studio.html) and double-click it: it works offline too.

1. **Click** the canvas to place vertices, then **click two vertices** to join them with a line.
2. **Select** any element to change its style, arrow, colour and label in the bar right above it.
3. Press <kbd>⌘</kbd> <kbd>E</kbd> to **export** the figure, <kbd>⌘</kbd> <kbd>S</kbd> to **save** the editable project as a `.json` file.

On Windows and Linux use <kbd>Ctrl</kbd> in place of <kbd>⌘</kbd>. For a finished example, download [showcase.json](https://feynman-studio.pages.dev/showcase.json) and drop it on the canvas. An illustrated guide is inside the app, under **Help**.

## Draw

<p align="center">
  <img src="docs/selection.png" width="100%" alt="The W line of the GW self-energy is selected, with its bar right above it">
</p>

- **Lines**: solid, dashed, dotted, dash-dot, sine, square wave, zig-zag, coil, gluon and phonon, with arrows, double lines for dressed propagators, curves and tadpoles.
- **Vertices**: 40 shapes, each with up to four LaTeX labels. <kbd>X</kbd> puts a vertex inside a line.
- **Kernels**: vertex functions, self-energies and two-particle kernels as single blocks with 2, 3, 4 or 6 legs. The attached lines follow when you move or rotate them.
- **Labels**: LaTeX everywhere, typeset as you type. Double-click a label to edit it.
- **Electron–phonon**: the phonon propagator as a spring and the coupling *g* as a rhombus, in the notation of Stefanucci and Perfetto.
- **Keldysh contour**: <kbd>K</kbd> marks the branch of a vertex (−, + or M).

To draw faster:

- **Sketch** (<kbd>P</kbd>): draw freehand; strokes, loops, waves and curls become clean lines and bubbles.
- **Insert into a line**: drag a diagram from the Library onto a line, and it splices itself in.
- **Arrange as equation**: scattered diagrams go on one row, with `=` and `+` between them.
- **Tidy up**: rows and columns straightened, spacings made equal, arcs made symmetric.

## Library

<p align="center">
  <img src="docs/library.png" width="100%" alt="The Library open on the Diagrams tab">
</p>

Press <kbd>L</kbd> for twelve ready-made diagrams, without labels, to write in your own notation:

- **Self-energies**: Hartree, Fock, *GW*, Fan–Migdal, Fan with rhombus vertices, Ehrenfest, Debye–Waller, phonon self-energy.
- **Equations and more**: Dyson, phonon Dyson, screened interaction *W*, polarization bubble.

It also holds kernels, 36 icons that explain a diagram, and **your own templates**, which you can export and share with colleagues.

## Export

<p align="center">
  <img src="docs/export.png" width="100%" alt="The Export panel with a live preview">
</p>

| Format | For |
|---|---|
| **TikZ** | LaTeX code that compiles as it is, also wrapped for Overleaf or Beamer |
| **TikZ-Feynman** | named vertices and edges such as `fermion` and `photon`, easy to edit by hand |
| **PDF, SVG** | vector figures |
| **PNG** | up to 4×, with a transparent background if you like |
| **Project (.json)** | the editable diagram |

*Figure Width* sets the real size of your document, so labels print at the size you chose. Export the selection, one diagram or every tab at once. A check before exporting finds overlapping labels, LaTeX errors and fermion arrows that do not balance at a vertex.

## Style

<p align="center">
  <img src="docs/style.png" width="88%" alt="The Diagram style dialog with the Slide preset selected">
</p>

*Diagram style* changes line widths, arrows, vertices, label font and colours of a whole diagram in one step. There are presets for a paper, notes, a slide and a poster, and you can save your own.

The app has light and dark themes. In **Settings** you choose the tools in the toolbar and the letter of each shortcut.

## Projects

- **Tabs**: every diagram of a paper or thesis in one file, each with its own undo.
- **Versions**: named snapshots to go back to.
- **Find and replace** in the labels of all diagrams, for when the notation changes.
- **Present**: the tabs become full-screen slides. **Animate**: a video of the diagram being drawn.
- **Share link**: the whole diagram travels inside the link, and nothing is uploaded.

## AI

<p align="center">
  <img src="docs/ai.png" width="100%" alt="Gemini asked to draw the GW self-energy: the diagram is on the canvas">
</p>

Describe a diagram in words, or attach a photo of a blackboard, and **Claude**, **Gemini** or **ChatGPT** draws it on the canvas as editable vertices and lines. One reply is one undo.

You need your own API key, and you pay the provider directly for what you use. The key stays in memory and is gone when you close the page. Without a key everything else works the same.

## Desktop app

`build_app.py` turns the page into an app with its own icon and window. You need Python 3 and the files of this repository:

```
python3 build_app.py
```

The app appears in the `dist` folder. On a Mac, add `--install` to copy it to Applications.

<details>
<summary>Requirements and first launch</summary>

<br>

| System | Result | Needs |
|---|---|---|
| **macOS** | `Feynman Studio.app` | Apple's Command Line Tools (the script offers to install them) |
| **Windows** | `Feynman Studio.exe` | an internet connection the first time |
| **Linux** | `feynman-studio` | an internet connection the first time |

Each system builds its own app. The macOS build has been tested; the Windows and Linux ones have not been tried yet, and reports are welcome.

The app is not signed, so the system asks for confirmation the first time: on macOS right-click it and choose **Open**; on Windows click **More info → Run anyway**.

</details>

## Privacy

Diagrams stay on your computer. The app connects to the internet only when you connect or write to an assistant, and then only to the provider you chose. API keys are never saved.

A Content-Security-Policy lets the page run only its own scripts. If you edit a script in `feynman_studio.html`, run `python3 csp-update.py` afterwards, or the page will not start.

## Shortcuts

| Key | Action |
|---|---|
| <kbd>⌘</kbd> <kbd>K</kbd> | search any action |
| <kbd>1</kbd> … <kbd>0</kbd> | line style |
| <kbd>L</kbd> · <kbd>P</kbd> · <kbd>O</kbd> · <kbd>F</kbd> | Library · Sketch · all diagrams · focus mode |
| <kbd>X</kbd> · <kbd>E</kbd> · <kbd>R</kbd> · <kbd>M</kbd> | vertex on a line · external vertex · rotate · mirror a pattern |
| <kbd>⌘</kbd> <kbd>E</kbd> · <kbd>⌘</kbd> <kbd>S</kbd> · <kbd>⌘</kbd> <kbd>O</kbd> | export · save · open |
| <kbd>⌘</kbd> <kbd>J</kbd> · <kbd>⌘</kbd> <kbd>,</kbd> | assistant · Settings |

The full list is in the app, under the keyboard button at the bottom right.

## Cite us

If Feynman Studio drew the figures of your paper or thesis, please cite it. The DOI of Feynman Studio is [10.5281/zenodo.25544925](https://doi.org/10.5281/zenodo.25544925).

```bibtex
@misc{FeynmanStudio,
  author       = {Moreci, Alessandro and Stefanucci, Gianluca},
  title        = {{Feynman Studio}: an editor for many-body {F}eynman diagrams},
  year         = {2026},
  version      = {3.2.2},
  doi          = {10.5281/zenodo.25544925},
  howpublished = {\url{https://feynman-studio.pages.dev}},
  note         = {Source: \url{https://github.com/alessandromoreci/Feynman-Studio}}
}
```

## Papers

Papers made with Feynman Studio:

- A. Moreci, E. Perfetto, G. Stefanucci, *Ab Initio Many Body Perturbation Theory of Electrons and Phonons with Cubic Anharmonicity*, preprint, [arXiv:2612.16327](https://arxiv.org/abs/2612.16327) (2026)

Have you used it in a paper of yours? [Write to us](mailto:moreci@roma2.infn.it) and we will add it here.

## Authors

**Alessandro Moreci**, PhD Student, University of Rome Tor Vergata<br>
[Email](mailto:moreci@roma2.infn.it) · [Google Scholar](https://scholar.google.com/citations?user=EmSuiQoAAAAJ) · [LinkedIn](https://www.linkedin.com/in/alessandro-moreci-a35bbb247/)

**Gianluca Stefanucci**, Associate Professor, University of Rome Tor Vergata<br>
[Email](mailto:gianluca.stefanucci@roma2.infn.it) · [Website](https://sites.google.com/view/gianlucastefanucci/) · [Google Scholar](https://scholar.google.com/citations?user=0yXi2uoAAAAJ) · [LinkedIn](https://www.linkedin.com/in/gianluca-stefanucci-35b8b0194/) · [ResearchGate](https://www.researchgate.net/profile/Gianluca-Stefanucci)

Found a bug or have an idea? [Open an issue](https://github.com/alessandromoreci/Feynman-Studio/issues) and, if you can, attach the `.json` project that shows it.

## License

[MIT](LICENSE) © 2026 Alessandro Moreci and Gianluca Stefanucci. Feynman Studio includes [KaTeX](https://katex.org), [MathJax](https://www.mathjax.org) and [jsPDF](https://github.com/parallax/jsPDF).
