# Contrato de salidas

- `out/.stamp-tools`: marca de herramientas verificadas.
- `out/.stamp-build`: marca de build (caché incremental).
- `out/MANIFEST.srcs`: SHA256 de scripts en `src/` para trazabilidad.
- `out/http.pid`: PID del proceso lanzado por `make run` (si aplica).
- `out/logs/http.log`: logs de ejecución (12-Factor: logs a stdout redirigidos).
- `dist/pc1-RELEASE.tar.gz`: paquete reproducible final.
- `dist/SHA256SUMS`: suma SHA256 del paquete.

Validación rápida:
- `bats -r tests` debe pasar.
- `sha256sum -c dist/SHA256SUMS` debe verificar OK.
