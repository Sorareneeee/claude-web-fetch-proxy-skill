# Changelog

## [1.0.0] - 2026-06-13

### Added
- Initial release — official network troubleshooter skill for Claude Code
- Three failure type diagnosis: Preflight Block, GFW Block, Proxy Config Error
- Quick diagnosis flow using curl
- `skipWebFetchPreflight` fix for Type A failures
- `curl --proxy` workaround for Type B failures
- Proxy port scanning via netstat/PowerShell
- ⚠️ Critical warning against global proxy env vars (setx)
- English + Chinese bilingual documentation
- MIT License
