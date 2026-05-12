# Colour Scheme Tester

A lightweight browser-based tool for designing and evaluating scientific colour palettes and colormaps with accessibility in mind.

This tool allows you to:

* Build and edit colour palettes
* Test colours under common colour vision deficiencies (CVD)
* Preview palettes in grayscale
* Generate perceptually smoother colormaps using LAB/LCH interpolation
* Assess grayscale conflicts and luminance separation
* Export palettes directly to:

  * CSS variables
  * Python / matplotlib colormaps

Designed especially for scientific visualisation, phase maps, simulation outputs, and publication figures. 

---

## Features

### Vision Simulation

Supports:

* Normal vision
* Grayscale
* Deuteranopia
* Protanopia

Useful for checking accessibility and avoiding problematic colour combinations. 

---

### Palette Builder

* Add/edit/remove colours
* Store colours persistently via `localStorage`
* Automatic grayscale conflict warnings
* Display of approximate perceptual luminance (`L*`) values

Great for:

* phase-field visualisation
* materials science phase maps
* topology/terrain maps
* UI colour systems

---

### Colormap Builder

Supports:

* LAB interpolation
* LCH interpolation
* Hue-direction control

Includes:

* luminance profile previews
* anchor editing
* discrimination strip preview

Useful for creating perceptually ordered colormaps for:

* stress fields
* densities
* temperature maps
* simulation outputs

---

### Accessibility Diagnostics

The tool automatically detects:

* low grayscale contrast pairs
* problematic luminance overlap

Pairs are classified as:

* OK
* Marginal
* Conflict

---

### Export Options

#### CSS Variables

```css
:root {
  --color-bcc: #94BD78;
  --color-hcp: #F19D4A;
}
```

#### Python / Matplotlib

```python
cmap = mcolors.LinearSegmentedColormap.from_list(...)
```

Ready to use directly in matplotlib workflows.

---

# Running Locally

Simply open the HTML file in a browser:

```bash
open index.html
```

or double-click the file.

No installation or dependencies required.

---

# Hosting via GitHub Pages

You can host this tool for free as a website using GitHub Pages.

## Setup

1. Upload the repository to GitHub
2. Ensure the main file is named:

```text
index.html
```

3. Go to:

```text
Repository → Settings → Pages
```

4. Under:

```text
Build and deployment
```

choose:

* Source: `Deploy from a branch`
* Branch: `main`
* Folder: `/root`

5. Save

Your site will become available at:

```text
https://YOUR_USERNAME.github.io/YOUR_REPOSITORY/
```

---

# Example Use Cases

* Scientific plotting
* Materials science phase visualisation
* Simulation post-processing
* UI/UX palette testing
* Accessibility validation
* Publication figure preparation

---

# Technologies

* Pure HTML/CSS/JavaScript
* No frameworks
* No dependencies
* Browser localStorage persistence

---

# Notes

* Colours are stored locally in your browser
* No data is uploaded anywhere
* Works fully offline after loading

---

# License

MIT License (recommended)

You can add a LICENSE file with:

```text
MIT License
Copyright (c) YEAR YOUR_NAME
```
