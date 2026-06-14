# SeeDataStructure

**让我看看你的代码!** — *Let me see your code!*

A graphical front-end for the [GDB](https://www.gnu.org/software/gdb/) debugger, built with Qt5. SeeDataStructure (Seer) provides a modern GUI for debugging C/C++ programs, with specialized tools for visualizing data structures, memory, and program state during execution.

---

## Features

- **Breakpoint & watchpoint management** — set, enable, and track breakpoints and watchpoints visually
- **Variable inspection** — browse local variables, function arguments, registers, and custom trackers
- **Data structure visualization** — visual renderers for arrays, linked lists, doubly-linked lists, and structs
- **Memory inspector** — hex viewer for raw memory regions
- **Stack & thread debugging** — inspect stack frames and switch between threads
- **Source code editor** — built-in editor with syntax highlighting, line numbers, breakpoint markers, and a mini-map
- **Configurable UI** — detachable tabs, key bindings, source path settings, and theme support
- **Qt5 Charts** — chart-based data visualization

---

## Requirements

- **C++ compiler** with C++11/14 support (GCC, Clang, MSVC)
- **Qt5** — Core, Gui, Widgets, PrintSupport, Charts
- **CMake** >= 3.x  *or*  **qmake** (included with Qt5)
- **GDB** — the GNU Debugger must be installed and on your `PATH`

---

## Building

### CMake (recommended)

```bash
mkdir build && cd build
cmake ..
cmake --build .
```

### qmake

```bash
qmake SeeDataStructure.pro
make
```

---

## Usage

```bash
# Start debugging a program (stops at first instruction)
./SeeDataStructure -start <program> [args...]

# Run a program immediately under GDB
./SeeDataStructure -run <program> [args...]

# Attach to a running process
./SeeDataStructure --attach <pid>

# Connect to a remote gdbserver
./SeeDataStructure --connect <host:port>

# Load a core dump
./SeeDataStructure --core <corefile> <program>
```

---

## Project Structure

```
SeeDataStructure/
├── main.cpp              # Entry point, CLI argument parsing
├── sdsmainwindow.*       # Main application window
├── BaseDebug/            # Breakpoints, watchpoints, catchpoints, source/function/library browsers
├── Editor/               # Source code editor with syntax highlighting
├── GdbCtrl/              # GDB process control and command interface
├── Stack/                # Stack frame inspection
├── Thread/               # Thread browser and frame viewer
├── Variable/             # Variable, register, logger, and tracker widgets
├── viz/                  # Data structure visualizers (arrays, memory, linked lists, structs)
├── cfgpage/              # Configuration pages (editor, key bindings, source paths)
├── myQT/                 # Custom Qt widgets (detachable tabs, zoom charts, etc.)
└── resources/            # Icons and assets
```

---

## License

Licensed under the [Apache License 2.0](LICENSE).
