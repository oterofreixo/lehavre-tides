# Mareas Le Havre para GitHub Pages

1. Crea un repositorio público en GitHub, por ejemplo `lehavre-tides`.
2. Sube `index.html`, `style.css` y `script.js` a la raíz del repositorio.
3. En Settings > Pages > Build and deployment, selecciona Deploy from a branch, `main`, `/(root)` y Save.
4. Abre la URL que GitHub Pages muestre en Settings > Pages.
5. Registra una cuenta en https://www.worldtides.info/apidocs y copia tu clave API. Introdúcela en la página y pulsa Conectar.

La clave queda en localStorage del navegador (no en el repositorio), pero es visible para quien tenga acceso a ese navegador y en las peticiones del navegador. No es un mecanismo seguro para secretos de alto valor. Cada visitante necesita su propia clave. WorldTides usa créditos por consulta; la recarga automática consume créditos.

Los valores son **predicciones**, no medidas instrumentales en tiempo real. Verifica el datum antes de cualquier uso operativo y consulta las fuentes oficiales del SHOM. Se requiere conexión a Internet para WorldTides y Chart.js.
