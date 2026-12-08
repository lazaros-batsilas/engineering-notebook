## Comprehensive Command Reference
### Basic MkDocs

### B.1. Environment and Dependency Management

| Command | Description |
| --- | --- |
| `source .venv/bin/activate` | Activate the project's virtual environment. |
| `command -v python` | Identify how the shell resolves the Python command. |
| `command -v mkdocs` | Identify how the shell resolves the MkDocs command. |
| `python -m pip show mkdocs` | Display information about the installed MkDocs package. |
| `python -m pip show mkdocs-material` | Display information about the installed Material for MkDocs package. |
| `python -m pip install -r requirements.txt` | Install the project's declared Python dependencies. |
| `mkdocs --version` | Display the installed MkDocs version. |

### B.2. Project Directory Diagnostics

| Command | Description |
| --- | --- |
| `pwd` | Display the current working directory. |
| `ls -a` | List directory contents, including hidden files and directories. |
| `cd ~/Projects/engineering-notebook` | Navigate to the project root. |

### B.3. Configuration and Content Diagnostics

| Command | Description |
| --- | --- |
| `git diff -- mkdocs.yml` | Inspect unstaged changes to the MkDocs configuration file. |
| `git grep -nF 'old-file-name.md'` | Search tracked files for literal references to a file name and display matching lines with their line numbers. |
| `git grep -lF 'old-file-name.md'` | List tracked files containing literal references to a file name. |

### B.4. Building and Validating the Website

| Command | Description |
| --- | --- |
| `mkdocs build` | Generate the static website in the configured output directory. |
| `mkdocs build --strict` | Build the website and treat warnings as build failures. |
| `mkdocs build --verbose` | Build the website with detailed diagnostic output. |
| `mkdocs build --strict --verbose` | Combine strict build validation with detailed diagnostic output. |
| `mkdocs build -f /path/to/mkdocs.yml` | Build the website using an explicitly specified configuration file. |

### B.5. Serving the Website Locally

| Command | Description |
| --- | --- |
| `mkdocs serve` | Start the MkDocs development server with automatic rebuilding and browser reloading. |
| `mkdocs serve -a 127.0.0.1:8080` | Start the development server on an alternative local port. |

### B.6. Serving Generated Static Files

| Command | Description |
| --- | --- |
| `python3 -m http.server 8080 --bind 127.0.0.1 --directory site` | Serve the generated static website independently of MkDocs on port 8080, restricting access to the local machine. |

### B.7. Command-Line Help

| Command | Description |
| --- | --- |
| `mkdocs build --help` | Display the available build options and their descriptions. |
| `mkdocs serve --help` | Display the available development server options and their descriptions. |

This article accompanies the blog post [Create Website with MkDocs](../../blog/posts/create-website-with-mkdocs.md)