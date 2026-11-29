# AI Strategic Lab — Publicación mediante GitHub Pages

Esta carpeta es el **sitio público** para el repositorio `ai-strategic-lab`.
Es equivalente al mecanismo de los diagnósticos existentes: **Zoho Sites muestra el artículo y un botón; GitHub Pages ejecuta el diagnóstico y el curso**.

## 1. Publicar en GitHub (solo archivos de esta carpeta)

1. En `https://github.com/drmiguelavila`, crea un repositorio **público** llamado `ai-strategic-lab`.
2. Sube a la **raíz** de ese repositorio: `index.html`, el PDF, `.nojekyll` y la carpeta `assets/` con su logo.
   No cargues el ZIP sin descomprimir: GitHub Pages necesita los archivos en la raíz.
3. Abre **Settings → Pages → Build and deployment → Source: Deploy from a branch**;
   selecciona rama `main`, carpeta `/(root)` y guarda.
4. Una vez que GitHub confirme la publicación, el curso **debería** abrir en:
   `https://drmiguelavila.github.io/ai-strategic-lab/`
   Esa URL es una **ruta prevista**, no verificada hasta publicar.
5. Prueba registro, diagnóstico, respuestas equivocadas, ruta 0/12 y 12/12,
   cierre y descarga del PDF en escritorio y móvil.

## 2. Configurar Supabase antes de recopilar datos reales

Los archivos públicos se entregan deliberadamente en `mode:'demo'`: **no guardan datos**.
El backend está en un ZIP separado; no subirlo al repositorio público.

- Utiliza el proyecto existente `rexcuxwghpgfoodslqnz`, con una tabla nueva
  `ai_lab_participantes`. No se modifican los registros previos.
- Crea la tabla y despliega la Edge Function desde el paquete backend.
- La función está preparada para aceptar el origen `https://drmiguelavila.github.io`
  además de los dominios de tu web.
- Publica un aviso de privacidad verdadero que cubra los datos recabados.
- En `index.html`, busca la constante `REGISTRO_CONFIG` y establece:
  `mode:'production'`, `avisoUrl:'URL REAL DE TU AVISO'`.
  `endpoint` ya tiene el nombre esperado de la función, pero **no está verificado
  que exista ni que responda**.
- Mantén las claves administrativas exclusivamente en Supabase, no en HTML ni GitHub.
- Antes de abrir al público revisa controles de abuso/CAPTCHA y políticas de datos.

## 3. Publicar tu artículo en Zoho Sites

Desde tu Strategic Assessment Center agrega una tarjeta o artículo con el título
**Inteligencia artificial: diagnóstico y aprendizaje personalizado**.

Explica brevemente el proceso y agrega un botón **Comenzar diagnóstico y curso**.
El destino del botón es la URL de GitHub Pages verificada tras la publicación.

No se necesita un Code Snippet en Zoho Sites.

## 4. Estructura publicada

- `index.html`: registro, 12 preguntas, rutas personalizadas, curso y cierre.
- `Manual_IA_para_principiantes_Dr_Miguel_Avila.pdf`: manual descargable al finalizar.
- `assets/logo_miguel_avila.png`: logotipo.
- `.nojekyll`: permite publicar archivos estáticos sin procesador Jekyll.

## Límites de verificación

Se ha preparado este repositorio y comprobado localmente la coherencia de sus enlaces.
Aún faltan publicar el repositorio, activar y probar la función real de Supabase,
colocar el aviso de privacidad, revisar el PDF desde la URL definitiva y hacer la prueba real
de registro en modo producción. No se ha editado ni tu web ni la base existente.
