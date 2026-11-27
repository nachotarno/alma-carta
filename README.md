# Alma Café · Carta QR

Carta digital de Alma Café para abrir con un código QR desde el celular o la tablet.

## Cómo se actualiza

1. Abrí la carta y tocá **Administrar carta** (al pie). PIN de prueba: `1234`.
2. Cambiá precios, fotos, disponibilidad o productos. Los cambios quedan guardados en ese dispositivo.
3. Tocá **Copiar menú (JSON)** y pegalo en un archivo `menu.json` en la raíz de este repo.
4. Al publicar `menu.json`, todos los clientes ven la carta nueva.

Las fotos de los productos van en `fotos/`. Las de ejemplo son de Unsplash (licencia libre).

## Publicar con GitHub Pages

Settings → Pages → Branch `main`, carpeta `/ (root)`. El QR apunta a la URL que da Pages.

> El PIN solo evita que un cliente entre al panel por accidente; no es una protección real.
