# Troubleshooting  
  
## Stream failure diagnostics checklist  
  
Capture the failure stage — don't treat every issue as a player error:  
  
1. **Provider discovery** — did any installed add-on declare a matching `stream` resource?  
2. **Provider request** — did `/stream/{type}/{id}.json` return a response?  
3. **Source validation** — is the URL/magnet valid, required headers present?  
4. **Torrent startup** — did the native DLL load and return a listening port?  
5. **Local route** — can the app reach the loopback HTTP endpoint?  
6. **Media source** — did `MediaPlayer` accept the URL and headers?  
7. **Decode** — does the codec/container work on the target device?  
8. **Seeking** — do byte-range requests return expected partial content?  
  
Use the app's playback diagnostics output. Never log auth keys, passwords, or credentials.  
  
## Common issues  
  
### Source-generated JSON metadata missing  
Serialization throws "type metadata not registered" → add the model type to `StremioJsonContext` and rebuild. Do not fall back to reflection-based serialization under the current AOT settings.  
  
### Native DLL missing / entry point not found  
- Confirm Cargo build completed for `x86_64-uwp-windows-msvc`  
- Confirm `streamio_torrent_bridge.dll` is in the x64 app output/package  
- Compare C# `LibraryImport` entry-point names with Rust exports  
- Ensure DLL architecture matches app architecture  
  
### Native bridge starts but can't access its data directory  
The app must pass explicit paths inside Windows app-container storage. The engine must not infer a project directory or write to the source checkout. Review `AppServices.InitializeEngineAsync` and `TorrentBridgeService`.  
  
### Credential Vault "element not found"  
A stale `PasswordVault` record can be returned by lookup even though its secret is unretrievable. `AuthService` discards the broken credential and allows legacy migration or signed-out startup. Don't make vault retrieval a hard startup dependency.  
  
### Catalog is empty  
- Confirm at least one installed provider has catalog capability (Add-ons page)  
- Check the manifest's resource and type declarations  
- Confirm the catalog ID and `/catalog/{type}/{id}.json` route  
- Only catalogs advertising the `search` extra are searched  
- An empty merged result doesn't mean all of Stremio is down — check per-provider errors  
  
### XAML build / generated binding errors  
Check the **first** XAML compiler error, not downstream C# errors. Confirm controls, converters, resource keys, and binding types exist in UWP/XAML — don't assume WinUI 3 APIs are available.  
  
## Validation expectations  
  
Record what was actually run. XML parse, source inspection, managed build, native build, MSIX package, emulator run, and physical Xbox test are different validation levels. Don't describe the app as console-verified unless the full workflow ran on target hardware.  