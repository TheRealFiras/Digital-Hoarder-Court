# Digital Hoarder

**A Python-based file analysis and storage management tool.**

Digital Hoarder is a project aimed at helping users understand and manage their storage by analyzing their filesystem and identifying unnecessary files, duplicate copies, and storage usage patterns.

The project is currently under development, focusing on building a reliable and efficient Python backend. A Flutter-based graphical interface is planned for the future.

## Features

- **Duplicate Detection:** Identify files with identical content using SHA-256 hashing and calculate potentially recoverable storage.
- **Large File Detection:** Identify files exceeding a configurable size threshold.
- **Extension Analysis:** Group files by extension and calculate their total count and storage usage.
- **Old File Detection:** Identify files that haven't been modified within a specified period.
- **Empty File & Folder Detection:** Find zero-byte files and empty directories.

## Technologies

- Python
- pathlib
- hashlib (SHA-256)
- datetime

## Development Status

**Currently under active development.**

| Component | Status |
|---|---|
| Filesystem Scanner | Implemented |
| Duplicate Detection | Implemented |
| Large File Analysis | Implemented |
| Extension Analysis | Implemented |
| Old File Analysis | Implemented |
| Empty File & Folder Detection | Implemented |
| Backend Reliability & Testing | In progress |
| CLI | Planned |
| API | Planned |
| Flutter Frontend | Planned |

## Future Plans

- Improve scanning performance and error handling.
- Expand file analysis capabilities.
- Develop a command-line interface (CLI).
- Build an API for communication between the backend and frontend.
- Create a Flutter-based graphical interface.
- Introduce safe file management and deletion workflows.

## Contributing

Suggestions, bug reports, and contributions are welcome!

## License

License not yet selected.
