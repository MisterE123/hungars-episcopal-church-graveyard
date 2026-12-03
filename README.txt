3DGS Perspectives Studio

Windows: run Launch Tour.exe. A local browser and control tab open. Stop the server from its control tab or close the launcher console.

Local network / Quest: in the launcher control tab, choose Share on this network. Scan the QR or enter the HTTPS address on a device on the same network. A self-signed certificate warning appears on first use; verify the address against the launcher before continuing. Allow the launcher through Windows Firewall on private networks if needed. Stop sharing from the control tab.

Hosting: upload this folder to a static HTTPS host (the EXE is only for local Windows viewing). Preserve subdirectories. Serve .js and .mjs with a JavaScript MIME type, such as text/javascript. Preserve each SOGS root (lod-meta.json or meta.json), every referenced chunk manifest and its WebP textures in their relative directories. Serve JSON as application/json, WebP as image/webp and .sog as application/octet-stream. Retained RAD files and companion chunks need HTTP Range / 206 responses. Configure CORS on a remote asset host.

Edit config/hosting.json to change assetBaseUrl (relative or HTTPS, ending with /) or sceneUrls overrides. These settings affect splats, not the application. Set collisionBaseUrl separately to host collision on a CDN; keep each collider folder whole (scene.voxel.json and scene.voxel.bin).

Reopen this folder in 3DGS Perspectives Studio to edit the tour. Runtime code is bundled locally. External links/custom pages may still depend on online services.

Export mode: referenced assets
