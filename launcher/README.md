# VI Runtime for RX 5600 XT — Launcher (v0.1.0)

Native C# .NET 8 WPF Windows launcher for VIctory's RX 5600 XT 6 GB target profile and legacy experimental RX 580 build.

## Build & Run

```powershell
dotnet build -c Release
.\bin\Release\net8.0-windows10.0.19041.0\ViRuntimeLauncher.exe
```

Optional CLI flags (for automated visual capture without launching the game):
- `--screenshot <path.png>` — renders the window and saves a PNG, then exits.
- `--dry-run` — opens with the Play dry-run command preview populated.
- `--warm-dry-run` — opens with the Prepare Shaders dry-run preview populated.

## Settings
Persisted to `%LOCALAPPDATA%\RpfViewer\launcher\settings.json`.

## License / Notice
Free community project. Built on VIctory (GPL-3.0) and community forks. Bring your own legally owned game copy.
