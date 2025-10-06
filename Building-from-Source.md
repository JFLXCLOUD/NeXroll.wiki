# Building from Source

This guide covers building NeXroll from source code for maintainers and contributors.

## Prerequisites

### Build Machine Requirements

- **Python 3.10+** (build-time only)
- **Git** for cloning the repository
- **NSIS 3.x** (`makensis` in PATH)
- **PyInstaller** and dependencies

### Python Dependencies

Install required packages:

```bash
pip install pyinstaller pywin32 pystray Pillow
```

Or from requirements file if available:

```bash
pip install -r requirements.txt
```

## Repository Setup

1. **Clone the repository:**

```bash
git clone https://github.com/JFLXCLOUD/NeXroll.git
cd NeXroll
```

2. **Initialize submodules** (if any):

```bash
git submodule update --init --recursive
```

## Build Process

### 1. Build Backend (PyInstaller)

```bash
py -m PyInstaller -y NeXroll\neXroll.spec
```

### 2. Build Service Wrapper

```bash
py -m PyInstaller -y NeXroll\NeXrollService.spec
```

### 3. Build Tray Application

```bash
py -m PyInstaller -y NeXroll\setup_plex_token.spec
py -m PyInstaller -y NeXroll\NeXrollTray.spec
```

### 4. Build Installer (NSIS)

```bash
makensis NeXroll\installer.nsi
```

## Output Files

After successful build, you'll find:

- `dist\NeXroll.exe` - Main web application
- `dist\NeXrollService.exe` - Windows Service wrapper
- `dist\setup_plex_token.exe` - Token setup helper
- `dist\NeXrollTray.exe` - System tray app
- `NeXroll\NeXroll_Installer.exe` - Complete installer

## Build Configuration

### PyInstaller Specs

The build process uses several `.spec` files:

- `neXroll.spec` - Main application bundle
- `NeXrollService.spec` - Service wrapper
- `NeXrollTray.spec` - Tray application
- `setup_plex_token.spec` - Token utility

### NSIS Installer

The `installer.nsi` script:

- Creates the installer executable
- Handles file copying and registry entries
- Sets up Start Menu shortcuts
- Configures Windows Service (optional)
- Manages firewall rules

## Development Builds

### Running in Development Mode

For development without PyInstaller:

```bash
# Install dependencies
pip install -r requirements.txt

# Run backend
python NeXroll/backend/main.py

# Or with uvicorn
uvicorn NeXroll.backend.main:app --host 0.0.0.0 --port 9393
```

### Frontend Development

The frontend is a built React application served by the backend. For development:

```bash
cd NeXroll/frontend
npm install
npm start  # Runs on port 3000
```

## Testing Builds

### Pre-Release Testing

1. **Install on clean Windows VM**
2. **Test all installation options**
3. **Verify Plex/Jellyfin connections**
4. **Test preroll upload and management**
5. **Check Windows Service functionality**
6. **Validate system tray operations**

### Automated Testing

Run the test suite:

```bash
python -m pytest NeXroll/test_*.py
```

## Release Process

### Version Management

1. **Update version in code:**
   - `NeXroll/version_info.txt`
   - Backend version constant
   - Frontend package.json

2. **Update changelog:**
   - `NeXroll/RELEASE_NOTES_vX.X.X.md`

3. **Tag release:**
   ```bash
   git tag v1.4.6
   git push origin v1.4.6
   ```

### GitHub Release

1. **Create release on GitHub**
2. **Upload installer executable**
3. **Attach checksums file**
4. **Write release notes**

### Checksums

Generate checksums for release verification:

```bash
# Windows
certutil -hashfile NeXroll_Installer.exe SHA256 > CHECKSUMS_v1.4.6.txt

# Linux/macOS
sha256sum NeXroll_Installer.exe > CHECKSUMS_v1.4.6.txt
```

## Build Troubleshooting

### PyInstaller Issues

**Common errors:**
- Missing dependencies: `pip install --upgrade pyinstaller`
- Import errors: Check Python path and virtual environment
- Large bundle size: Review included packages

**Debug builds:**
```bash
py -m PyInstaller --debug=all NeXroll\neXroll.spec
```

### NSIS Issues

**makensis not found:**
- Install NSIS from https://nsis.sourceforge.io/
- Add to system PATH
- Use full path: `C:\Program Files (x86)\NSIS\makensis.exe`

**Installer script errors:**
- Check file paths in `.nsi` script
- Verify all source files exist
- Review NSIS documentation

### Permission Issues

**Windows build problems:**
- Run command prompt as administrator
- Check antivirus exclusions
- Disable real-time protection during build

### Memory Issues

**Large builds failing:**
- Increase virtual memory
- Build components separately
- Use `--onedir` instead of `--onefile` for debugging

## Cross-Platform Considerations

### Windows-Specific

- Uses Windows-specific APIs for services and tray
- Registry integration for installer
- Windows Event Log integration

### Path Handling

- Proper handling of Windows/Unix path separators
- UNC path support for network shares
- Case-insensitive path matching on Windows

## Contributing

### Code Style

- Follow PEP 8 for Python code
- Use type hints where possible
- Include docstrings for functions

### Testing

- Add unit tests for new features
- Test on multiple Windows versions
- Validate installer on clean systems

### Documentation

- Update this wiki for new features
- Keep README.md current
- Document API changes

## Security Considerations

### Build Security

- Use trusted dependencies
- Scan for vulnerabilities
- Sign executables when possible

### Runtime Security

- Secure token storage
- Proper permission handling
- Input validation

## Performance Optimization

### Bundle Size

- Minimize included dependencies
- Use UPX compression
- Strip debug information

### Startup Time

- Optimize imports
- Use lazy loading where possible
- Pre-compile Python bytecode

## Advanced Topics

### Custom Build Scripts

Create automated build scripts:

```batch
@echo off
echo Building NeXroll...

py -m PyInstaller -y NeXroll\neXroll.spec
if %errorlevel% neq 0 exit /b %errorlevel%

py -m PyInstaller -y NeXroll\NeXrollService.spec
if %errorlevel% neq 0 exit /b %errorlevel%

py -m PyInstaller -y NeXroll\NeXrollTray.spec
if %errorlevel% neq 0 exit /b %errorlevel%

makensis NeXroll\installer.nsi
if %errorlevel% neq 0 exit /b %errorlevel%

echo Build completed successfully!
```

### CI/CD Integration

Set up automated builds with GitHub Actions:

```yaml
name: Build
on: [push, pull_request]

jobs:
  build:
    runs-on: windows-latest
    steps:
    - uses: actions/checkout@v2
    - name: Set up Python
      uses: actions/setup-python@v2
      with:
        python-version: '3.10'
    - name: Install dependencies
      run: pip install pyinstaller pywin32
    - name: Build
      run: |
        py -m PyInstaller -y NeXroll\neXroll.spec
        py -m PyInstaller -y NeXroll\NeXrollService.spec
        py -m PyInstaller -y NeXroll\NeXrollTray.spec
    - name: Upload artifacts
      uses: actions/upload-artifact@v2
      with:
        name: build-artifacts
        path: dist\
```

This ensures consistent, reproducible builds for every commit.