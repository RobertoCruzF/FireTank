# FireTank (Netlify)

## ✅ Cambios incluidos en esta versión
- Favicon del navegador: `assets/favicon.png` (ícono de fuego).
- Sección de texto (Home) con tipografía y tamaño ajustados.
- Beneficios con íconos estilo referencia.
- "Cómo funciona" con letra más pequeña.
- En compra: badge "Más popular" más pequeño y responsivo.
- Página de compra con 2 imágenes (la segunda es la foto extra que pediste).
- Stock dinámico desde `data/stock.json`.

## Panel de administración (Stock)
Se agregó un panel de administración para que solo ustedes puedan actualizar el stock:

- URL: `/admin/`
- Editor: Decap/Netlify CMS
- Archivo que se edita: `data/stock.json`
- La web lee ese archivo y muestra stock en:
  - Home (Modelos)
  - Página de compra (producto.html). Si el stock es 0, se deshabilita "Agregar al carrito".

### Activación en Netlify (rápido)
1) Netlify → **Site settings → Identity → Enable Identity**
2) Identity → **Services → Git Gateway → Enable Git Gateway**
3) Identity → **Invite users**:
   - rcruz@miuandes.cl
   - ohiriart1997@gmail.com
4) Cada usuario acepta el mail y define su contraseña (pueden usar `Firetank2026`).
5) Identity → **Settings**: Registration = **Invite only**

Luego entrar a:
- `https://TU-SITIO.netlify.app/admin/`

> Nota: Al guardar stock, Netlify hará un deploy automático. Cuando termine el deploy, el stock se verá actualizado para todos los visitantes.
