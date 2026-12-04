Slopkit offline cache fix
=========================
Serve the contents of the outer slopkit folder as-is.
Open http://192.168.137.1:8081/slopkit/index.html (adjust host root accordingly).
The server MUST send .appcache as text/cache-manifest (not text/plain or application/octet-stream).
Keep server on until caching finishes; then test the exact same URL with server off.
Do not change hostname, port, or path between online and offline runs.
If server root IS the slopkit folder, open /index.html instead.
External Google Fonts in poops.html are optional and cannot be guaranteed offline.
The cache cannot fix exploit operations that require an actual network listener.
