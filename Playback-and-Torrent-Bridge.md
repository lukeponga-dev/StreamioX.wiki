# Playback and Torrent Bridge  
  
## Playback pipeline  
  
1. User opens a media details page.  
2. `StreamService` queries add-ons declaring `stream` for the type/content ID.  
3. Returned sources are presented in the details/player flow.  
4. Direct sources go to the playback layer with supported headers.  
5. Torrent sources are converted by `TorrentBridgeService` into loopback HTTP URLs.  
6. The shared Windows `MediaPlayer` / `MediaPlayerElement` consumes the URL.  
  
`PlaybackSessionService` owns the shared `MediaPlayer` and warms it up at startup.  
  
## Direct HTTP playback  
  
Subject to Xbox/Windows codec, container, protocol, and header support plus FFmpeg integration. A valid URL does not guarantee decode. The playback service filters unsafe or transport-controlled headers (Host, Range, Content-Length, Connection) before forwarding provider headers.  
  
## Torrent playback  
  
### Native component  
  
`native/torrent-bridge` builds `streamio_torrent_bridge.dll` — a Rust library embedding the EngineFS torrent engine (librqbit backend) with an Xbox-specific Axum HTTP adapter:  
http://127.0.0.1/:/stream//
  
The native server handles torrent metadata, peer discovery, buffering, byte-range reads, and seeking. The managed app does not implement BitTorrent.  
  
### Managed startup  
  
`AppServices.InitializeEngineAsync` creates an `rqbit_dht` directory in `ApplicationData.Current.LocalFolder` and starts `ITorrentBridgeService`, which:  
  
- Creates DHT/config directory under app-local storage  
- Creates a torrent cache under `ApplicationData.Current.LocalCacheFolder`  
- Starts the native library on requested port 11470 (actual bound port returned by the bridge)  
- Exposes the local server address to the playback flow  
- Stops the server via the exported stop function and clears cached URLs  
  
### Stream URL construction  
  
- Info hash normalized from hex or Base32, or extracted from a magnet URI  
- Provider magnet parameters preserved: `xs=` (exact sources), `ws=` (web seeds), trackers  
- Stremio file index preserved; missing index → `-1` so the native server picks the best video file instead of blindly taking file 0  
  
### Native ABI  
  
Managed declarations call:  
  
- `streamio_torrent_bridge_start` — UTF-8 null-terminated config/cache paths, requested port, output port  
- `streamio_torrent_bridge_stop`  
- `streamio_torrent_bridge_last_error`  
  
Keep declarations synchronized with the Rust exports.  
  
## FFmpeg integration  
  
The project references `FFmpegInteropX.UWP` and has a managed FFmpeg playback service, but the Xbox bridge README states FFmpeg setup is disabled in the Xbox configuration — HLS transcoding and format conversion are **not** enabled. The NuGet package's presence does not mean every format/code path is active.  
  
## Known limitations  
  
- Torrent bridge is **x64 UWP only** — not wired for x86 or ARM64  
- A successful Rust build does not prove DLL loading works inside the Xbox app container  
- A successful package does not prove loopback networking, peer connectivity, seeking, or playback on console hardware  
- Direct playback limited by Xbox/Windows codec/container support  
- No FFmpeg HLS transcoding/format conversion in the Xbox bridge config  
- The full path has **not** been runtime-verified on an Xbox console  