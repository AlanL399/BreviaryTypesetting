# Breviary Typesetting Project

**Retypesetting and translating historical breviaries**

---

### Table of Contents
1. [Project Overview](#project-overview)
2. [Projects](#projects)
3. [Project Notes](#project-notes)
4. [Usage & Installation](#usage-and-installation)
5. [Contributing](#contributing)
6. [License](#license)
7. [Acknowledgments](#acknowledgments)
8. [Contact](#contact)

---

### Project Overview
The Breviary Typesetting Project is dedicated to typesetting and translating historical breviaries with LaTeX. More details at the [GitHub page](https://alanl399.github.io/BreviaryTypesetting/).

### Projects
This repository contains work on the following breviaries:

- **1563 Breviary of the Holy Cross** (*Quignones*): There are Latin and English versions.
- **1256 Dominican Breviary** (*Humbert*): The Breviary excerpts from Humbert's Ordinal. There are two versions, a regular and a pocket-sized PDF.
- **1775 Mozarabic Breviary** (*Gothicum*): A LaTeX reproduction of the 1775 Breviary.

### Project Notes

- **Quignones**: 
  - **Typography**: Retains original u/v usage; e caudatas are converted to "ae".
  - **Abbreviations**: Words are expanded where marked by tildes.

- **Humbert**:
  - **Typography**: Uses modern u/v conventions, but keeps the medieval variant spellings.
  - **Abbreviations**: Words are expanded where marked by tildes.

### Usage & Installation
To compile:
1. Clone the repository
2. Ensure LuaLaTeX is installed.
	- Also ensure the fonts are installed. Most fonts are sourced from Google Fonts. 
3. Navigate to the directory and compile with `lualatex [filename].tex`.

### Contributing
Contributions are welcome! If you’d like to contribute by proofreading, suggesting ideas, or enhancing  the LaTeX layout, please open a pull request or reach out through GitHub.

### License
This project is licensed under the **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)**. You are free to share, adapt, and build upon the work as long as appropriate credit is given, and any derivative works are licensed under the same terms.

*This project was previously released under CC BY-SA 4.0 (as seen in the printed editions of Humbert). As of December 19th, 2026, the code is now available under CC BY 4.0.*

### Acknowledgments
Special thanks to:
- [Monumenta.ch](https://monumenta.ch) for patristic sources.
- [Wikisource](https://wikisource.org/) for additional patristic sources.
- [Corpus Corporum](https://mlat.uzh.ch/home) for Patrologia Latina (Migne)
- [jgabc](https://github.com/bbloomf/jgabc) for the Psalter