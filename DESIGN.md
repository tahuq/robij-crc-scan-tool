# robij-crc-scan-tool design notes

These design notes explain why robij-crc-scan-tool keeps its crc scan report sorted, small and free of runtime dependencies.

Goal: crc scan for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Tar stores Unix permissions and owners that zip usually does not, so this case is handled explicitly.
