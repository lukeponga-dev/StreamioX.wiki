# Getting Started  
  
## Requirements  
  
- .NET target: `net10.0-windows10.0.26100.0`  
- Minimum Windows platform: `10.0.19041.0`  
- Visual Studio with UWP tooling, Windows application development workload, and C++ build tools  
- Rust stable **and** nightly toolchains, plus `rust-src`, for the x64 torrent bridge  
- Platforms: x86, x64, arm64 (managed); **x64 only** for the native bridge  
- NativeAOT and MSIX tooling enabled  
  
> The UWP + NativeAOT combination is toolchain-sensitive. A successful restore does not prove the app compiles, packages, or runs.  
  
## Rust bridge prerequisites  
  
```powershell  
rustup toolchain install nightly --profile minimal --component rust-src  
```
## Build (Visual Studio Developer PowerShell, repo root)
```powershell
dotnet restore .\StreamioX.slnx  
dotnet build .\StreamioX.slnx -c Debug -p:Platform=x64  
```
## The x64 MSBuild target runs Cargo and copies the DLL into the app package output. Equivalent standalone native build:
```powershell
cargo +nightly build -Z build-std=std,panic_abort --manifest-path .\native\torrent-bridge\Cargo.toml --target x86_64-uwp-windows-msvc --release  
```
## Managed-only build (skips the bridge — no working torrent playback):
```powershell
dotnet build .\StreamioX.App\StreamioX.App.csproj -c Debug -p:Platform=x64 -p:BuildTorrentBridge=false  
```
## Visual Studio workflow
- Open StreamioX.slnx.
- Set StreamioX.App as startup project.
- Select x64 (the only arch with a configured torrent bridge).
- Debug for development, Release for package validation.
- Check both managed output and Cargo target output.
- Test controller focus, back navigation, catalog loading, sign-in, stream selection, and playback independently.

## Configuration and local data
- Windows ApplicationData for settings, cache, add-on storage
- Stremio auth keys in PasswordVault; legacy LocalSettings tokens migrated
- Add-on manifests installed from HTTP(S) URLs and cached locally
- The torrent engine receives app-container-safe paths — it must never depend on a repo/project directory at runtime
- Never commit PFX files, passwords, auth keys, or API keys
## Contributing guidelines
- Keep changes focused; preserve the controller-first experience
- Changing API models → update StremioJsonContext
- Changing native exports → keep Rust ABI and C# LibraryImport declarations in sync
- Adding a service → interface in Services/Interfaces, implementation in Services, register in AppServices.Configure(); view models stay transient
- Update docs when build requirements, service flows, or runtime capabilities change
