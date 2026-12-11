# findants-site

Sitio público de **Find Ants**: página de presentación, política de privacidad y
términos de uso. Son tres páginas HTML estáticas, sin build y sin dependencias.

## Por qué existe

Google exige que toda app OAuth en producción tenga una homepage pública y una
política de privacidad alojadas en un dominio propio verificado, además de
enlazarlas en el consent screen. Este sitio cumple ese requisito y sirve como
carta de presentación de la app.

El contexto completo del trámite (proyecto de Google Cloud, verificación del
dominio y paso a producción) está documentado en el repo de la app:
`find-ants-frontend/docs/sitio-web-y-publicacion-oauth.md`.

## Estructura

```
index.html      Presentación: qué es Find Ants, funciones y cómo funciona el respaldo
privacy.html    Política de privacidad (incluye el texto de Limited Use de Google)
terms.html      Términos de uso
styles.css      Todo el diseño; sin frameworks ni fuentes externas
assets/         Logo y favicon
```

## Desarrollo local

Abrir `index.html` en el navegador, o levantar un servidor estático:

```bash
python3 -m http.server 8080
```

## Deploy

GitHub Pages desde la rama `main`, carpeta raíz (`/`). Cada push a `main`
publica automáticamente.

Cuando el dominio esté confirmado:

1. Crear el archivo `CNAME` en la raíz con el dominio, sin `https://` ni `www`
   (por ejemplo `findants.cl`).
2. Configurar los registros DNS en el proveedor elegido.
3. Activar *Enforce HTTPS* en Settings → Pages.

## Pendientes

- [ ] Confirmar el dominio definitivo y agregar `CNAME`.
- [ ] Confirmar el correo de soporte (hoy el sitio usa `isaac.rojas.it@gmail.com`).
- [ ] Reemplazar el dominio de ejemplo en `canonical` y etiquetas Open Graph.
- [ ] Agregar capturas de la app cuando existan.
