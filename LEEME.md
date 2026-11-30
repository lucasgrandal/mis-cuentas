# Mis Cuentas – instalación en el iPhone

## 1. Súbela a GitHub Pages (gratis)
1. Crea una cuenta en https://github.com si no la tienes.
2. Pulsa **New repository**, ponle un nombre (por ejemplo `mis-cuentas`) y márcalo como **Public**.
3. En el repositorio, pulsa **Add file → Upload files** y arrastra TODOS los archivos de esta carpeta
   (index.html, manifest.json, sw.js, icon-180.png, icon-192.png, icon-512.png). Pulsa **Commit changes**.
4. Ve a **Settings → Pages**. En "Branch" elige `main` y la carpeta `/ (root)` y pulsa **Save**.
5. En uno o dos minutos tendrás la dirección: `https://TU-USUARIO.github.io/mis-cuentas/`

Desde Linux también puedes hacerlo por terminal:
```
cd mis-cuentas
git init && git add . && git commit -m "Mis Cuentas"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/mis-cuentas.git
git push -u origin main
```

## 2. Instálala en el iPhone
1. Abre la dirección en **Safari**.
2. Pulsa **Compartir** (el cuadrado con la flecha) → **Añadir a pantalla de inicio** → **Añadir**.
3. Ábrela siempre desde el icono: así funciona a pantalla completa y sin conexión.

## Importante sobre tus datos
- Los datos se guardan solo en tu iPhone, dentro de la app. No se suben a ningún sitio
  (aunque la web esté publicada, nadie más ve tus movimientos).
- Si borras el icono de la pantalla de inicio, **se borran los datos**.
- Haz copias de vez en cuando: **Ajustes → Exportar copia (JSON)** → "Guardar en Archivos".

## Probarla en el ordenador
```
cd mis-cuentas
python3 -m http.server 8000
```
y abre http://localhost:8000

## Actualizar la app
Cambia los archivos, súbelos de nuevo y en `sw.js` cambia `miscuentas-v1` por `miscuentas-v2`.
