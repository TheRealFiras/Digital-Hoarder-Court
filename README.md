# Digital Hoarder

**Take control of your storage. Understand every file.**

Digital Hoarder is an open-source storage analysis and file management project designed to help users understand, inspect, and manage their filesystem efficiently.

Built around a modular Python backend, Digital Hoarder analyzes filesystem data, identifies duplicate files, categorizes storage usage, and provides meaningful insights into how disk space is consumed.

The project aims to provide two ways to interact with your filesystem: a lightweight command-line interface (CLI) for developers and automation, and a modern Flutter desktop application for users who prefer a graphical experience.

---

## ✨ Features

### 🔍 Filesystem Scanning
- Recursive directory scanning.
- File and folder metadata collection.
- File size, extension, modification date, and path extraction.
- Structured filesystem information.
- Efficient metadata reuse across analysis modules.

### 📁 Duplicate File Detection
- Identify duplicate files using SHA-256 hashing.
- Group identical files together.
- Calculate duplicate storage consumption.
- Estimate potentially recoverable disk space.

### 📊 Storage Analysis
- Analyze files by extension.
- Calculate file counts and total storage consumption per extension.
- Identify large files.
- Generate structured storage statistics.

### 🧠 Advanced Analysis *(Planned)*
- Old and rarely modified file detection.
- Empty-file and empty-directory detection.
- Extension-based category grouping.
- Storage distribution analysis.
- Intelligent cleanup recommendations.

### 💻 Multiple Interfaces *(Planned)*
- Python CLI for developers and automation.
- Flutter desktop application.
- Structured JSON reports.
- Interactive storage visualization.

---

## 🏗️ Architecture

Digital Hoarder follows a modular architecture that separates filesystem scanning, analysis, and result aggregation.

```text
                 DIGITAL HOARDER
                        |
              Filesystem Scanner
                        |
                 Scanned Data
                        |
              Analysis Modules
                 /    |    \
                /     |     \
          Duplicates Large Extensions
                \     |     /
                 \    |    /
              Result Aggregator
                        |
                Structured Report
                        |
                 +------+------+
                 |             |
                CLI       Flutter UI
```

Each analysis module operates on the already-scanned file list, avoiding unnecessary repeated filesystem traversal.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core backend and analysis engine |
| Flutter | Desktop graphical interface |
| SHA-256 | Duplicate file identification |
| JSON | Structured report export |
| Typer *(planned)* | CLI development |
| Rich *(planned)* | Enhanced terminal interface |

---

## 🎯 Project Goals

Digital Hoarder aims to:

- Make storage analysis accessible and understandable.
- Help users identify unnecessary storage consumption.
- Provide reliable duplicate-file detection.
- Offer efficient filesystem analysis.
- Support both terminal-based and graphical workflows.
- Maintain a modular, extensible architecture.
- Provide a foundation for future intelligent storage management.

---

## 🚧 Development Status

Digital Hoarder is currently under active development.

**Implemented:**
- Recursive filesystem scanning.
- File metadata collection.
- SHA-256-based duplicate detection.
- Duplicate statistics.
- Large-file analysis.
- Extension-based file analysis.
- Centralized structured result aggregation.

**Planned:**
- Old-file analysis.
- Empty-file and empty-directory detection.
- Category-based storage analysis.
- Advanced storage statistics.
- Python CLI.
- Flutter desktop application.
- JSON report exporting.

---

## 🤝 Contributing

Contributions, ideas, bug reports, and suggestions are welcome.

Whether you're interested in filesystem analysis, Python development, Flutter, performance optimization, or storage management, there are plenty of opportunities to contribute.

---

## 📜 License

License information will be added before the first public release.

---

**Digital Hoarder — Understand your storage. Take control of your files.**
