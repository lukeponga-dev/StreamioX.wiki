# Architecture  
  
## Design goals  
  
Native, controller-first Stremio-compatible client for Xbox. Primary code is C# / UWP XAML. It talks to Stremio-compatible add-on servers over HTTP/JSON and delegates playback to the Windows media stack. The Rust component is limited to the torrent bridge — it is not the app's UI or protocol layer.  
  
## Application layers  
  
| Area | Responsibility |  
|---|---|  
| `Views` | XAML pages, controls, UI event integration |  
| `ViewModels` | Presentation state and commands (CommunityToolkit.Mvvm) |  
| `Models` | Stremio manifests, catalog/meta/stream responses, account and playback data |  
| `Services` | HTTP, auth, add-on lifecycle, catalog/search, metadata, stream resolution, playback |  
| `Navigation` | Route enum and navigation service |  
| `Themes`, `Layout`, `Helpers` | Shared visual resources, TV layout constants, focus/conversion helpers |  
| `AppServices` | DI composition root and torrent-engine initialization |  
| `native/torrent-bridge` | Rust library exposing a small C ABI and local HTTP stream endpoint |  
  
## Dependency injection  
  
`AppServices.Configure()` builds the service provider. Navigation and Stremio services are singletons; page view models are transient.  
  
Key registrations:  
  
- `StremioClient` — typed HTTP client for add-on requests  
- `IAuthService` / `AuthService` — account session and add-on sync  
- `IAddonService` / `AddonService` — installed manifests and provider capabilities  
- `ICatalogService` / `CatalogService` — catalog and search requests  
- `IMetadataService` / `MetadataService` — metadata lookup  
- `IStreamService` / `StreamService` — stream resource lookup  
- `ITorrentBridgeService` / `TorrentBridgeService` — native torrent server lifecycle and local URL generation  
- `FFmpegPlaybackService`, `PlaybackSessionService` — playback integration and shared player session  
  
## Stremio protocol flow  
  
### Add-on installation and refresh  
  
1. User supplies a manifest URL, or account sync imports an add-on descriptor.  
2. `AddonService` normalizes the URL to an HTTP(S) `manifest.json` endpoint.  
3. Manifest is fetched via `StremioClient` and validated (ID, name, supported resources).  
4. Resource names, supported types, ID prefixes, catalogs and metadata are retained locally.  
5. Manifests refresh at init; a failed refresh is isolated so last-known-good remains.  
6. The official Cinemeta manifest is installed on first init and protected from uninstall.  
  
### Catalog and search  
  
`CatalogService` selects providers declaring the `catalog` resource for the requested type:  
  