<h1 align="center">Files</h1>

<p align="center">
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/language-C%2B%2B-00599C" alt="C++" /></a>
  <a href="https://visualstudio.microsoft.com/"><img src="https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91" alt="Visual Studio" /></a>
  <a href="https://www.microsoft.com/windows"><img src="https://img.shields.io/badge/platform-Windows-0078D6" alt="Windows" /></a>
</p>

**Repository:** [github.com/ArcKnight01/Files](https://github.com/ArcKnight01/Files)

## Table of Contents

- [Installation](#installation)
- [Build](#build)
- [Usage](#usage)
- [File Structure](#file-structure)
- [Key Files](#key-files)
- [Authors and Contributors](#authors-and-contributors)
- [Notes](#notes)

A C++ file I/O practice project (Visual Studio).

Created December 2021.

## Installation

- Windows with [Visual Studio](https://visualstudio.microsoft.com/) and the "Desktop development with C++" workload

```bash
git clone https://github.com/ArcKnight01/Files.git
```

## Build

Open `Files.sln` in Visual Studio, select a configuration (Debug/Release, x86/x64), and build with **Build > Build Solution**.

## Usage

Run from Visual Studio with **Debug > Start Without Debugging** (Ctrl+F5).

## File Structure

```text
Files/
├── Files/
│   ├── Files.vcxproj
│   ├── Files.vcxproj.filters
│   ├── ReadingFiles.cpp
│   └── test.txt
├── .gitattributes
├── .gitignore
├── Files.sln
└── README.md
```

## Key Files

- [`Files.sln`](Files.sln): Visual Studio solution.
- [`Files/ReadingFiles.cpp`](Files/ReadingFiles.cpp): Program source (`main`).

## Authors and Contributors

- [ArcKnight01](https://github.com/ArcKnight01): Repository owner.

## Notes

- Tracked project files are currently deleted from the working tree (unstaged); this README describes the committed `HEAD` contents.

## Notes

- The README from before the coding-standards reformat is kept as [`README_OLD.md`](README_OLD.md).
