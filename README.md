# Eventra Business Admin - canal de publicacion

Repositorio de **artefactos**. No contiene codigo fuente.

| Campo | Valor |
|---|---|
| Aplicacion | Eventra Business Admin |
| Tag de canal | `business-admin-latest` |
| Manifiesto | `latest-business-admin.json` |
| Clave de firma | `CE5D771CEF1D8844` |

## Por que es publico

El updater de Tauri descarga **sin autenticacion**. Un repositorio privado le
devuelve 404 y la aplicacion deja de recibir actualizaciones.

Por eso el codigo vive en un repositorio privado y los artefactos aqui:
es la unica forma de que ambas cosas sean ciertas a la vez.

## Reglas

- Aqui **solo** entran instaladores firmados y manifiestos. Nunca codigo.
- Un canal por aplicacion (`AP-9.1`). Este repositorio no sirve a ninguna otra.
- Los nombres de asset **no se renombran** nunca: el manifiesto apunta a ellos y
  GitHub ya reescribio nombres de forma inestable en el pasado, rompiendo un canal
  con un 404 silencioso.
- La URL se **lee del manifiesto**, jamas se construye desde el nombre del producto.

_Creado por la orden `INFRA-REL-002` - separacion de canales compartidos._