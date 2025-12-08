
# Graphite Changelog

---

### 📝 Missing Features & Notes
- 🚧 3D support, package manager, UI improvements, binary builds, templates, optimization, automated tests, and more are planned (see Roadmap.md)

## v1.0.1 – 2025-12-08
- Added sandbox mode testing before script execution for safer runtime edits.
- Improved edge-case handling in core modules: `Graphite`, `Flags`, `AppRenderer`, `ScriptLoader`.
- Enhanced error handling in `ScriptController`.

## v1.0.0 – 2025-12.05
- Introduced sandbox mode for safe script execution.
- Improved script destroy logic for better stability.
- Separated rendering logic into `CWindow` via `AppRenderer`.

## v0.1.0 – Prototype
- Implemented hot-loading for scripts (edit and reload instantly).
- Added basic 2D visualization with points.
- Added help, init, and verbose flags.
- Enabled multiple point rendering.
- Added installation and interface setup.
- Provided simple example and installation guide.
- Added documentation and auto-create features.
