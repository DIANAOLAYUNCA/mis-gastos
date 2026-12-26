# Mis gastos

App de celular para anotar gastos y ver cuánto queda del sueldo cada mes.

**Abrir la app:** https://dianaolayunca.github.io/mis-gastos/

![Vista previa](vista-previa.png)

## Cómo instalarla en el celular
- **iPhone:** abre el enlace en Safari → botón Compartir → "Agregar a inicio".
- **Android:** abre el enlace en Chrome → menú ⋮ → "Instalar app" o "Agregar a pantalla principal".

## Privacidad
Los gastos se guardan solo en el celular de quien la usa (almacenamiento local del navegador). No se envían a ningún servidor ni se suben a este repositorio. En ajustes hay botones para guardar y restaurar una copia de seguridad.

## Técnica
HTML, CSS y JavaScript sin frameworks ni compilación. Es una PWA: `manifest.webmanifest` permite instalarla y `sw.js` la deja funcionar sin internet.
