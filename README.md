# 📄 Políticas de Image2Text - GitHub Pages

Este directorio contiene las políticas requeridas por Google Play Store.

## 📋 Archivos Incluidos

- **index.html** - Landing page de la app
- **privacy-policy.html** - Política de Privacidad (OBLIGATORIA para Play Store)
- **terms-of-service.html** - Términos de Servicio (Recomendado)

## 🚀 Cómo Publicar en GitHub Pages (GRATIS)

### Opción 1: Repositorio Dedicado (Recomendado)

1. **Crear nuevo repositorio en GitHub:**
   ```
   Nombre: image2text-policies
   Descripción: Privacy Policy and Terms of Service for Image2Text app
   Público: ✅ (debe ser público para GitHub Pages gratis)
   ```

2. **Subir los archivos:**
   ```bash
   cd /home/alf/Desktop/image2text

   # Crear repo local
   git init
   git add docs/
   git commit -m "Add privacy policy and terms"

   # Conectar con GitHub (reemplaza con tu usuario)
   git remote add origin https://github.com/TU-USUARIO/image2text-policies.git
   git branch -M main
   git push -u origin main
   ```

3. **Activar GitHub Pages:**
   - Ve a Settings → Pages
   - Source: Deploy from a branch
   - Branch: main
   - Folder: /docs
   - Save

4. **¡Listo! Tus URLs serán:**
   ```
   https://TU-USUARIO.github.io/image2text-policies/
   https://TU-USUARIO.github.io/image2text-policies/privacy-policy.html
   https://TU-USUARIO.github.io/image2text-policies/terms-of-service.html
   ```

### Opción 2: Mismo Repositorio del Proyecto

Si ya tienes un repositorio público del proyecto:

1. Estos archivos ya están en `/docs`
2. Ve a Settings → Pages
3. Selecciona: Branch main → /docs folder
4. Save

URLs: `https://TU-USUARIO.github.io/TU-REPO/privacy-policy.html`

## ⚠️ ANTES DE PUBLICAR

### Actualizar Email de Contacto

Los archivos tienen placeholders. Busca y reemplaza:

```html
<!-- Busca esto en privacy-policy.html y terms-of-service.html: -->
<strong>support@cinax.com</strong>

<!-- Reemplaza con un email real, por ejemplo: -->
<strong>alfredo@gmail.com</strong>
<!-- O crea uno gratis: cinaxapps@gmail.com -->
```

### Crear Email Profesional (Opciones)

**Opción 1: Gmail gratis**
- Crear: `cinaxapps@gmail.com`
- Usar para contacto de la app

**Opción 2: Cuando tengas dominio**
- Email profesional: `support@cinax.ia`

## 📝 Personalización Adicional

### Cambiar Logo/Icono

Agrega tu logo en `index.html`:

```html
<img src="icon.png" alt="Image2Text" style="width: 100px; margin-bottom: 20px;">
```

### Actualizar Link de Google Play

Cuando publiques la app, actualiza en `index.html`:

```html
<!-- Línea 72: Cambiar esto -->
<a href="#" class="cta">Descargar en Google Play</a>

<!-- Por esto (con tu package name): -->
<a href="https://play.google.com/store/apps/details?id=com.image2text.app" class="cta">
  Descargar en Google Play
</a>
```

## ✅ Verificación

Después de publicar en GitHub Pages:

1. Abre las URLs en un navegador
2. Verifica que se vean correctamente
3. Verifica HTTPS (GitHub Pages lo activa automáticamente)
4. Copia las URLs para usarlas en Google Play Console

## 🔗 Usar en Google Play Console

Cuando crees tu app en Play Console:

1. **App Content → Privacy Policy**
   - URL: `https://TU-USUARIO.github.io/image2text-policies/privacy-policy.html`

2. **Store listing (opcional)**
   - Website: `https://TU-USUARIO.github.io/image2text-policies/`

## 📊 Estadísticas (Opcional)

Si quieres ver cuántas visitas tienes, agrega Google Analytics:

```html
<!-- Agregar antes de </head> en cada archivo -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
```

## 🔄 Actualizaciones

Para actualizar las políticas:

```bash
# Edita los archivos HTML
# Luego:
git add docs/
git commit -m "Update privacy policy"
git push
```

Los cambios se reflejan en 1-2 minutos en GitHub Pages.

## ⏰ Tiempo Estimado

- Crear repositorio: 2 minutos
- Subir archivos: 3 minutos
- Activar GitHub Pages: 1 minuto
- Esperar activación: 1-5 minutos
- **Total: ~10 minutos**

## 💡 Tips

- Las URLs de GitHub Pages son permanentes y GRATIS
- Puedes usar un dominio custom más adelante si quieres
- GitHub Pages usa HTTPS automáticamente (requerido por Google)
- No hay límite de visitas para páginas estáticas

## 🆘 Problemas Comunes

**"404 Not Found"**
- Espera 5 minutos después de activar Pages
- Verifica que la rama sea "main" y folder "/docs"
- Verifica que el repo sea público

**"No puedo activar Pages"**
- El repositorio debe ser público (para plan gratis)
- Debes tener verificado tu email en GitHub

**"Los archivos no se actualizan"**
- GitHub Pages puede tomar 1-5 minutos en actualizar
- Limpia caché del navegador (Ctrl+F5)

## 📞 Soporte

Si tienes problemas:
- [GitHub Pages Documentation](https://docs.github.com/pages)
- [GitHub Community](https://github.community/)
