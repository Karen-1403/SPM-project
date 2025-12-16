# Software Project Management - Online Course Registration Portal

This repository contains the project management documentation for the **Online Course Registration Portal** project, developed as a group project for Software Project Management course.

## Project Overview

The Online Course Registration Portal is a web-based system designed to streamline the course registration process for students. Key features include:
- Automated prerequisite validation
- Waitlist management
- Real-time timetable conflict detection
- Scalable architecture supporting 1,000+ concurrent users

## Document Structure

This project uses LaTeX for professional document preparation. The main document is `main.tex`, which includes all chapters.

### Folder Structure

```
software-project-management-project/
├── main.tex                    # Main LaTeX document
├── references.bib              # Bibliography file
├── README.md                   # This file
├── .gitignore                  # Git ignore rules
├── chapters/                   # Chapter files
│   ├── 00-cover.tex           # Cover page
│   ├── 01-abstract.tex        # Abstract
│   ├── 02-introduction.tex    # Introduction
│   ├── 03-project-charter.tex # Project Charter
│   ├── 04-constraints.tex     # Time, Scope, Cost Constraints
│   ├── 05-project-phases.tex  # Project Phases
│   ├── 06-wbs.tex            # Work Breakdown Structure
│   ├── 07-gantt-chart.tex    # Gantt Chart
│   ├── 08-aon-critical-path.tex # AON and Critical Path  
│   ├── 09-pert-analysis.tex  # PERT Analysis
│   ├── 10-npv-analysis.tex   # NPV Analysis
│   ├── 11-cash-flow.tex      # Cash Flow
│   ├── 12-payback-roi.tex    # Payback and ROI
│   ├── 13-raci-chart.tex     # RACI Chart
│   ├── 14-risk-analysis.tex  # Risk Analysis
│   ├── 15-schedule-analysis.tex # Schedule Analysis
│   └── 16-cost-estimation.tex # Cost Estimation
└── images/                     # Images and diagrams
    └── (place your PDF/EPS/SVG images here)
```

## Compilation Instructions

### Prerequisites

You need a LaTeX distribution installed:
- **Windows:** MiKTeX or TeX Live
- **macOS:** MacTeX
- **Linux:** TeX Live

The document uses the `fontspec` package which requires **XeLaTeX** or **LuaLaTeX**.

### Compiling the Document

#### Option 1: Using XeLaTeX (Recommended)

```bash
cd software-project-management-project
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```

#### Option 2: Using LuaLaTeX

```bash
cd software-project-management-project
lualatex main.tex
bibtex main
lualatex main.tex
lualatex main.tex
```

**Note:** LaTeX needs to be run multiple times to:
1. First run: Generate document structure
2. BibTeX: Process bibliography
3. Second run: Resolve references
4. Third run: Finalize table of contents and cross-references

### Using an IDE

Recommended LaTeX editors:
- **Overleaf** (online, collaborative)
- **TeXstudio** (cross-platform)
- **TeXmaker** (cross-platform)
- **VS Code** with LaTeX Workshop extension

Configure your IDE to use XeLaTeX as the compiler.

## Image Guidelines

### Vector Graphics Only

**IMPORTANT:** All images MUST be in vector format to ensure they don't pixelate when zooming:
- **Preferred formats:** PDF, EPS, SVG
- **Avoid:** PNG, JPEG, BMP (raster formats)

### Creating Vector Images

1. **MS-Visio diagrams:** Export as PDF or EPS
2. **MS-Project Gantt charts:** Export as PDF
3. **Excel charts:** Save as PDF
4. **Hand-drawn diagrams:** Use draw.io, Lucidchart, or similar tools and export as PDF/SVG

### Inserting Images

Place all images in the `images/` folder and reference them in LaTeX:

```latex
\includegraphics[width=0.8\textwidth]{diagram-name.pdf}
```

The `.pdf` extension is optional as LaTeX will auto-detect.

## Customization

### Update Cover Page

Edit `chapters/00-cover.tex`:
- Replace university name and logo
- Update course code and name
- Add group member names and IDs
- Update academic year and semester

### University Logo

1. Obtain university logo in vector format (PDF, EPS, or SVG)
2. Save as `images/university-logo.pdf`
3. Update path in `chapters/00-cover.tex` if using different filename

## Bibliography

Add references to `references.bib` in BibTeX format:

```bibtex
@book{pmbok2021,
  title={A Guide to the Project Management Body of Knowledge (PMBOK Guide)},
  author={{Project Management Institute}},
  year={2021},
  publisher={Project Management Institute},
  edition={7th}
}
```

Cite in document: `\cite{pmbok2021}`

## Team Collaboration

### Git Workflow

1. **Before editing:**
   ```bash
   git pull origin main
   ```

2. **After editing:**
   ```bash
   git add .
   git commit -m "Updated [chapter name]: [brief description]"
   git push origin main
   ```

3. **Best practices:**
   - Commit frequently with clear messages
   - Pull before starting work to avoid conflicts
   - Each team member can work on different chapters simultaneously
   - Communicate via issues or group chat when modifying shared files

## Formatting Guidelines

The document follows strict formatting requirements:
- **Main title:** 14pt Calibri Bold
- **Subtitles:** 12pt Calibri Bold
- **Main text:** 12pt Calibri
- **Captions:** 10pt Calibri
- **Spacing:** 12pt before paragraphs, 6pt after
- **Line spacing:** Single
- **Paragraph indent:** 0.5 inch (tab)
- **Justification:** Both sides

These are already configured in `main.tex`.

## Troubleshooting

### Font Issues

If Calibri font is not found:
1. **Windows:** Calibri should be pre-installed
2. **macOS/Linux:** Install MS Core Fonts or use alternative: `\setmainfont{Liberation Sans}` in `main.tex`

### Compilation Errors

- Ensure you're using XeLaTeX or LuaLaTeX, not PDFLaTeX
- Check that all `\input{}` chapter files exist
- Verify image files exist in `images/` folder
- Check for unclosed braces `{}` or environments

### Missing Packages

Run your LaTeX package manager:
- **MiKTeX:** Packages auto-install on first use
- **TeX Live:** `tlmgr install <package-name>`

## Group Members

- Student 1 Name (ID: XXXXXXXXX)
- Student 2 Name (ID: XXXXXXXXX)
- Student 3 Name (ID: XXXXXXXXX)
- Student 4 Name (ID: XXXXXXXXX)
- Student 5 Name (ID: XXXXXXXXX)

*(Update with actual names and IDs)*

## Academic Integrity

This document template is provided as a starting point. All content must be original work by the group members. Proper citations are required for all external sources.

## License

This project is for academic purposes only. © 2025 Project Team.

---

**Last Updated:** December 2025
