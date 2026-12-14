# MAPBIOMAS 5.0 — Releases

Repositorio **público** exclusivo para distribución de actualizaciones compiladas de MAPBIOMAS 5.0.

Contiene únicamente:

- Puntero del canal PROD (channels/prod/current.json)
- Manifiestos firmados Ed25519
- Paquetes incrementales (host, backend, frontend, updater, resources)
- Hashes y metadata de distribución

**No** contiene código fuente, claves privadas, credenciales, datos de usuarios, CLC, COG ni assets institucionales.

El código fuente permanece en el repositorio privado `Santiago-Barreto/MAPBIOMAS_5`.

## Feed PROD

`https://raw.githubusercontent.com/Santiago-Barreto/MAPBIOMAS_5_RELEASES/main/channels/prod/current.json`

Los clientes verifican firmas Ed25519 con la clave pública embebida. Las firmas protegen autenticidad e integridad; no proporcionan confidencialidad.

## Instaladores iniciales

Los instaladores Full/Light se distribuyen por canales institucionales (Drive), no desde este repositorio.
