# Log técnico de la nube

| Fecha | Sesión | Qué pasó |
|---|---|---|

- 2026-12-31 BR: el primer `git pull --rebase` dejó el clon en HEAD desacoplado; `git push origin main` fue rechazado (non-fast-forward) hasta hacer `git checkout -B main HEAD`.
- 2026-12-31 ES tarde: 5 push rechazados por carreras con otras rutinas; el pull --rebase dejó HEAD desacoplado y hubo conflicto en cola.md (resuelto conservando ambas líneas).
