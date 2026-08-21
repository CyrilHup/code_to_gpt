# code_to_gpt

Code to GPT is a project explorer that helps you prepare source code for large language models (GPT, ChatGPT, etc.). It lets you browse a project's file tree, select files by extension or manually, and generates a formatted concatenation of the selected files (with file paths and separators) that can be copied to the clipboard and pasted into an LLM chat.

The repository contains two implementations of the same idea:

- A desktop application built with Tkinter (`code_to_gpt.py`).
- A web application built with Flask (`app.py`) providing a REST API and a browser-based interface.

## Features

Both versions share the same core workflow:

- Browse a project directory as a hierarchical tree (lazy loading of subdirectories).
- Select files by extension (checkbox list, select/deselect all) or manually per file.
- Automatically generate the concatenated code of selected files, prefixed with file paths.
- Copy the tree structure, the generated code, or both to the clipboard.
- Simple search by file name and advanced search (name, extension, modification date).
- Favorites: bookmark frequently used directories.
- Hidden items: hide files/folders from the tree and toggle their visibility.
- Light/dark theme support.
- Settings persistence in JSON configuration files.

Desktop version (`code_to_gpt.py`):

- Graphical interface styled with ttkbootstrap (themes `flatly`/`darkly`).
- Drag & drop of a folder onto the window to open it.
- Background threads for tree loading and searching, with a progress bar and status bar.
- Debounced automatic regeneration of the generated code on selection changes.
- Context menu on tree items: open, open with..., rename, delete, copy path, add/remove favorites, hide, select/deselect.
- Settings window: theme, code font family and size, management of recognized text extensions.
- Keyboard shortcuts: Ctrl+O (open), Ctrl+F (search), F2 (rename), Delete (delete), Ctrl+Shift+F (advanced search).

Web version (`app.py` + `templates/index.html`):

- Browser UI built with jsTree, jQuery, Alpine.js and Tailwind CSS (loaded from CDNs).
- File preview pane for the currently selected file.
- Back/forward navigation history in the tree.
- REST API endpoints: `/api/tree`, `/api/preview`, `/api/code`, `/api/options`, `/api/options/extensions`, `/api/options/favorites`, `/api/options/hidden`, `/api/options/hidden_extensions`, `/api/tree_structure`, `/api/search`, `/api/fs/rename`, `/api/fs/delete`.
- Rename/delete of files and folders from the browser (restricted to the working directory).
- Tree structure export excluding common directories (`node_modules`, `__pycache__`, `.git`, `.venv`, `venv`).

## Tech Stack

- Python 3
- Web version: Flask (only dependency declared in `requirements.txt`), HTML/CSS/JavaScript with jsTree, jQuery, Alpine.js and Tailwind CSS via CDN
- Desktop version: Tkinter/ttk plus the third-party packages `pillow`, `ttkbootstrap` and `tkinterdnd2` (imported by the script but not listed in `requirements.txt`)
- Configuration stored in JSON files

## Installation

Requires Python 3 installed on your machine.

```bash
# Clone the repository
git clone https://github.com/neptune2716/code_to_gpt.git
cd code_to_gpt

# Create and activate a virtual environment (optional but recommended)
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/macOS
source venv/bin/activate

# Install dependencies for the web version
pip install -r requirements.txt

# Additional dependencies required only for the desktop version
pip install pillow ttkbootstrap tkinterdnd2
```

## Usage

### Web version

```bash
python app.py
```

Then open http://127.0.0.1:5000 in your browser. The application explores the directory from which it was started (`os.getcwd()`): launch it from the root of the project you want to extract code from.

Typical workflow:

1. Browse the tree in the left panel and check the files you want to include.
2. In the Options tab, adjust extension filters, favorites and hidden items.
3. Open the Code tab to see the generated concatenation.
4. Use Copy Tree / Copy Code / Copy All and paste the result into your LLM chat.

### Desktop version

```bash
python code_to_gpt.py
```

A window opens ("Explorateur de Projet"). Choose the project path (browse field, drag & drop, favorites or double-click navigation), tick file extensions or select individual files through the context menu, then copy the generated code from the "Code généré" tab.

### Configuration files

Settings are stored as JSON and persist between sessions:

- Desktop version: `preferences.json`, `favorites.json`, `hidden_items.json` in the project root (plus `project_explorer.log`).
- Web version: `data/preferences.json`, `data/favorites.json`, `data/hidden_items.json`.

These files are personal settings and are excluded from version control via `.gitignore`.

## Project Structure

```
code_to_gpt/
├── app.py                  # Flask web server and REST API
├── code_to_gpt.py          # Standalone Tkinter desktop application
├── requirements.txt        # Python dependencies (Flask)
├── explication.md          # Detailed French architecture documentation
├── data/                   # Runtime configuration of the web version
│   ├── preferences.json
│   ├── favorites.json
│   └── hidden_items.json
├── static/
│   ├── js/
│   │   ├── tree-init.js    # jsTree initialization and navigation logic
│   │   └── codepanel.js    # Alpine.js component for options/code tabs
│   └── images/
│       └── icons/          # Folder/file icons used by the interfaces
└── templates/
    └── index.html          # Single-page UI of the web version
```

See `explication.md` for an in-depth description of the application's architecture and behavior.
