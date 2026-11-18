# StreamioX Wiki  
  
**A controller-first Stremio-compatible media client for Xbox One and Xbox Series X|S.**  
  
StreamioX is a native Windows/UWP application built with C# and XAML, designed around the Xbox controller and the 10-foot television experience. It combines a managed C# presentation layer with a native Rust torrent bridge (`streamio_torrent_bridge.dll`) for peer-to-peer streaming over loopback HTTP.  
  
> **Project status: engineering prototype.** Build and packaging configuration, Stremio-compatible service integrations, and an embedded torrent bridge exist — but this is not Xbox Store validated or confirmed end-to-end on every console.  
  
## Wiki pages  
  
| Page | Contents |  
|---|---|  
| [[Architecture]] | Service layers, DI, Stremio protocol flow, native bridge boundary |  
| [[Getting Started]] | Requirements, build steps, Rust toolchain, packaging |  
| [[Playback and Torrent Bridge]] | Playback pipeline, torrent bridge ABI, FFmpeg notes, limitations |  
| [[Troubleshooting]] | Diagnostics checklist and common failure modes |  
  
## Features  
  
- **Xbox interface:** Home, Discover, Search, Library, Add-ons, Details, Player, Settings, and Diagnostics routes  
- **Controller-first interaction:** focus-aware XAML controls, D-pad navigation, consistent shell  
- **Stremio-compatible services:** account authentication, add-on manifests, catalogs, metadata, stream resources  
- **Local persistence:** add-ons and sessions stored via Windows app storage and `PasswordVault`  
- **Playback:** shared Windows `MediaPlayer`, FFmpegInteropX integration, optional torrent-to-local-HTTP bridge  
  
## Repository layout  
  
| Path | Purpose |  
|---|---|  
| `StreamioX.App/` | UWP/XAML app: pages, view models, services, models, themes |  
| `StreamioX.App/Views/` | Main shell and feature pages |  
| `StreamioX.App/ViewModels/` | MVVM presentation logic (CommunityToolkit.Mvvm) |  
| `StreamioX.App/Services/` | Stremio, account, add-on, catalog, stream, playback, torrent services |  
| `StreamioX.App/Models/` | API/app data models; source-generated JSON metadata |  
| `StreamioX.App/Navigation/` | Route enum and navigation service |  
| `native/torrent-bridge/` | Rust UWP native library + local HTTP torrent adapter |  
| `native/stream-server/` | Upstream research checkout — **not** the app's bridge project |  
| `docs/` | Architecture, development, playback, privacy, planning docs |  
  
## Architecture at a glance  
  
1. XAML pages bind to view models.  
2. View models call interfaces registered in `AppServices`.  
3. Services use `StremioClient` for HTTP with source-generated JSON (`StremioJsonContext`).  
4. Add-on manifests describe the catalog/meta/stream resources each provider supports.  
5. Playback resolves a stream to a direct URL or a loopback URL served by the torrent bridge.  