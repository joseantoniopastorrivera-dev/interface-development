<p align="center">
  <img src="docs/assets/header.svg" alt="Interface Development: DI, 2nd year of DAM, Java Swing and NetBeans" width="100%">
</p>

<p align="center"><b>Practicals and notes for Interface Development (DI): human-computer interaction, usability and Java Swing.</b></p>

2nd year of DAM, 2026-27, IES Isidra de Guzmán. The material comes from two sources:

| Source | Role |
| --- | --- |
| Module virtual classroom (DAM2-DI, EducaMadrid) | What is taught and assessed in class. Practicals use **Java with Swing and NetBeans**. |
| UC3M open course *Interfaces de Usuario* (2021), [OCW](https://ocw.uc3m.es/course/view.php?id=268) | Theory linked from units 1 and 4 of the virtual classroom. Its practicals use HTML5, CSS3, JavaScript and jQuery; the course index is in [`guia-de-aprendizaje.png`](guia-de-aprendizaje.png). |

---

## Getting started

```powershell
git clone https://github.com/joseantoniopastorrivera-dev/interface-development.git
cd interface-development
```

Every Java project is a Maven project for JDK 17. Open its folder in NetBeans (*File > Open Project*) and press **Run (F6)**, or build and run it from a terminal:

```powershell
cd unidad-2-editores-visuales-netbeans/calculadora-simple
mvn package
java -cp target/classes es.isidraguzman.di.calculadora.Calculadora
```

<details>
<summary><b>Every runnable project and its main class</b></summary>

| Project | Main class |
| --- | --- |
| `unidad-2-editores-visuales-netbeans/calculadora-simple/` | `es.isidraguzman.di.calculadora.Calculadora` |
| `examen/calculadora-clasica/` | `es.isidraguzman.di.calculadora.CalculadoraClasica` |
| `examen/componentes-propios/` | `es.isidraguzman.di.componentes.DemoComponentes` |
| `examen/simulador-torrent/` | `es.isidraguzman.di.torrent.SimuladorTorrent` |

The review PDF is rebuilt with `python examen/herramientas-repaso/generar.py`, which needs the Python packages `markdown` and `pypdf` and Node with `playwright-core` (`npm install` in `examen/herramientas-repaso/`).

</details>

The repo has no unit tests. GitHub Actions runs markdownlint on every Markdown file for each pull request and each push to `main`; run the same check locally with `npx markdownlint-cli2 "**/*.md"`.

---

## Virtual classroom

| Folder | Contents |
| --- | --- |
| [`unidad-1-y-4-interfaces-de-usuario-y-usabilidad/`](unidad-1-y-4-interfaces-de-usuario-y-usabilidad/) | Colour psychology; theory from topics 1 to 5 of the UC3M course |
| [`unidad-2-editores-visuales-netbeans/`](unidad-2-editores-visuales-netbeans/) | Java applications with a graphical user interface in NetBeans; [`calculadora-simple/`](unidad-2-editores-visuales-netbeans/calculadora-simple/) is the Swing reference example, commented line by line (Maven project for NetBeans) |

<details>
<summary><b>Links from the virtual classroom</b></summary>

- Units 1 and 4: video [*Tu cerebro te miente 400 veces al día*](https://www.youtube.com/watch?v=GUWC3Nr_AZ8).
- Unit 2: [*Introduction to Programming Using Java, Version 9.0, Swing Edition*](https://math.hws.edu/javanotes-swing/) (Javanotes, David J. Eck). A PDF of version 9.0 (2022) is in [`recursos/libros/swing/javanotes-9-swing-edition.pdf`](recursos/libros/swing/javanotes-9-swing-edition.pdf) under CC BY-NC-SA 4.0; download newer versions from that link.
- Unit 2: [Java Swing books](https://freecomputerbooks.com/javaGuiBooks.html) on freecomputerbooks. Many of its downloads are unauthorised copies of commercial books; these are genuinely free:
  - [Creating a GUI With Swing](https://docs.oracle.com/javase/tutorial/uiswing/index.html), Oracle's official tutorial.
  - [Java Programming Tutorial: GUI Programming](https://www3.ntu.edu.sg/home/ehchua/programming/java/j4a_gui.html), Chua Hock Chuan (NTU Singapore).
  - [Java Swing Tutorial](https://zetcode.com/javaswing/), Jan Bodnar (ZetCode).

</details>

---

## UC3M course

| Folder | Contents |
| --- | --- |
| [`tema-1-interaccion-persona-ordenador/`](tema-1-interaccion-persona-ordenador/) | Note 1.1 and Norman model exercises (briefs, solutions and worked answers) |
| [`tema-2-interfaces-de-usuario/`](tema-2-interfaces-de-usuario/) | Notes 2.1 to 2.4 (interfaces, usability, methodology and prototyping, accessibility) and HTA, GOMS and KLM exercises |
| [`tema-3-interfaces-de-usuario-web/`](tema-3-interfaces-de-usuario-web/) | Notes 3.1 and 3.2 (web design and its principles) and exercises on prototyping and Nielsen's heuristics |
| [`tema-4-la-interaccion-con-las-interfaces/`](tema-4-la-interaccion-con-las-interfaces/) | Notes 4.1 (interaction design) and 4.2 (evaluation and inspection methods) |
| [`tema-5-interfaces-de-usuario-avanzadas/`](tema-5-interfaces-de-usuario-avanzadas/) | Note 5.1 (interaction paradigms) |
| [`practicas/`](practicas/) | `tecnologias-web.pdf` (HTML5, CSS3, JavaScript and jQuery, the basis of every practical) and one folder per practical: 1 HTML5 and CSS3, 2 JavaScript and jQuery, 3 design methodology and prototyping |
| [`caso-practico/`](caso-practico/) | Case study brief (topic 4) |
| [`recursos/`](recursos/) | Reference books for the whole course in `libros/`: Swing (Javanotes 9), JavaFX and computer graphics |
| [`examen/`](examen/) | My exam preparation: study guide (`guia-estudio-examen-di.md` and `.pdf`), the review PDF with a linked index, diagrams and a bank of 85 questions (`repaso-examen-di.pdf`, built from `repaso/` with `herramientas-repaso/generar.py`), and three supporting Maven projects for NetBeans: `calculadora-clasica/` (Windows style), `componentes-propios/` (`CampoNumerico` and `Semaforo`) and `simulador-torrent/` (minimal torrent client with menu and table), with their screenshots in `img/`. `fallos.md` logs the test questions I miss until I answer each one right twice. Not to be confused with `examenes/`, which holds past papers |
| [`examenes/`](examenes/) | Past papers for the whole subject from the January 2016, 2017 and 2018 sittings, with solutions |

---

## Resources

Free books whose licence allows redistribution, downloaded from the author's or project's website. Use the source link to look for newer versions.

| File | Book | Licence | Source |
| --- | --- | --- | --- |
| [`recursos/libros/swing/javanotes-9-swing-edition.pdf`](recursos/libros/swing/javanotes-9-swing-edition.pdf) | *Introduction to Programming Using Java*, v9.0 Swing Edition (2022), David J. Eck; Java 17 with Swing | CC BY-NC-SA 4.0 | <https://math.hws.edu/javanotes-swing/> |
| [`recursos/libros/javafx/learning-javafx-rip-tutorial.pdf`](recursos/libros/javafx/learning-javafx-rip-tutorial.pdf) | *Learning JavaFX*, Stack Overflow contributors | CC BY-SA | <https://riptutorial.com/ebook/javafx> |
| [`recursos/libros/javafx/javafx-documentation-project.pdf`](recursos/libros/javafx/javafx-documentation-project.pdf) | *JavaFX Documentation Project* | CC BY-NC-ND 4.0 | <https://fxdocs.github.io/docs/html5/> |
| [`recursos/libros/graficos/introduction-to-computer-graphics-1-4.pdf`](recursos/libros/graficos/introduction-to-computer-graphics-1-4.pdf) | *Introduction to Computer Graphics*, v1.4 (2023), David J. Eck | CC BY-NC-SA 4.0 | <https://math.hws.edu/graphicsbook/> |

---

## Maintainer

| | Name | GitHub | Role |
| --- | --- | --- | --- |
| <img src="https://github.com/joseantoniopastorrivera-dev.png?size=120" width="60" height="60" alt="José Antonio Pastor Rivera"> | **José Antonio Pastor Rivera** | [@joseantoniopastorrivera-dev](https://github.com/joseantoniopastorrivera-dev) | Creator |
