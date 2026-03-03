# KW File Indexer

## Purpose

Scan a directory recursively and generate a structured markdown file index. The tool organizes files by folder and lists each file with its extension. The index is written to `FILE_INDEX.md` in the target directory and provides a quick overview of directory contents.

## Requirements

- Python 3.10+
- Windows or Linux
- No external dependencies

## Quick Start

```bash
python kw_file_indexer.py C:\Projects\MyApp
```

## Usage

```bash
python kw_file_indexer.py <path> [options]
```

### Options

- `path` - Path to the directory to scan (required, positional)
- `--verbose` - Print progress while scanning (shows each folder being processed)
- `--version` - Show tool version and exit

## Output

The tool creates a file named `FILE_INDEX.md` in the target directory. The index is structured with:

- A top-level heading: `# File Index`
- A second-level heading for each folder (relative path from the scan root)
- A bulleted list of files in each folder with their extensions

Files are sorted alphabetically (case-insensitive) within each folder. Folders are sorted alphabetically in the output. The index file itself (`FILE_INDEX.md`) is automatically excluded from the listing.

## Safety Notes

- **Recursive scanning**: The tool scans all subdirectories within the target directory
- **Overwrites without warning**: If `FILE_INDEX.md` already exists in the target directory, it will be overwritten
- **Permission errors**: Folders or files with denied permissions are skipped with a warning printed to stderr
- **Read-only operation**: The tool only reads the directory structure; it does not modify any existing files except the index file it creates

## Examples

### Generate index for a project directory

```bash
python kw_file_indexer.py C:\Projects\MyApp
```

### Generate index with verbose output

```bash
python kw_file_indexer.py C:\Projects\MyApp --verbose
```

### Generate index for the current directory

```bash
python kw_file_indexer.py .
```

### Generate index for a deeply nested project

```bash
python kw_file_indexer.py C:\Users\Dev\Documents\Projects\WebApp
```

### Generate index with progress tracking

```bash
python kw_file_indexer.py C:\Source\LargeProject --verbose
```

### Generate index for a network path

```bash
python kw_file_indexer.py \\server\share\projects\app
```
