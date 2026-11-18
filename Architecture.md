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

/catalog/{type}/{catalogId}.json

  
Search is only sent to catalogs advertising a `search` extra. Results are merged, duplicate IDs filtered, and per-provider failures isolated.  
  
### Stream resolution  
  
1. Type + content ID go to `StreamService`.  
2. Providers declaring `stream` with matching type/ID support are selected.  
3. Each is queried via `/stream/{type}/{id}.json` concurrently.  
4. Provider failures are isolated; successful results surface while slower providers continue.  
5. Responses are cached briefly in memory. A stream may be a direct HTTP source or torrent-backed.  
  
## Authentication and account sync  
  
`AuthService` supports device-link flow (QR/browser approval + polling), email/password login, auth-key login, profile refresh, logout, and import/export of the account add-on collection.  
  
- Auth keys persist in Windows `PasswordVault` (with legacy LocalSettings migration).  
- Sync is conservative: if remote descriptors can't be imported, the remote collection is not overwritten with a partial local list.  
- Only HTTP(S) manifest transports are imported; legacy/IPFS transports need dedicated adapters.  
  
## Serialization and NativeAOT  
  
`StremioClient` uses `System.Text.Json` with `StremioJsonContext` as the type-info resolver. New serialized model types **must** be registered in the source-generated context — reflection-based serialization is restricted under NativeAOT.  
  
## Navigation  
  
Routes: Home, Discover, Library, Search, Add-ons, Settings, Details, Player, Diagnostics. The shell and navigation service own transitions; feature pages should not add parallel navigation.  
  
## Native bridge boundary  
  
The managed app calls three exports from `streamio_torrent_bridge.dll`:  
  
- `streamio_torrent_bridge_start`  
- `streamio_torrent_bridge_stop`  
- `streamio_torrent_bridge_last_error`  
  
The server starts with explicit app-container-safe config/cache paths. Keep C# `LibraryImport` declarations aligned with the Rust exports.  
  