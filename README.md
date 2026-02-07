# Respira — Offline (PC) + base reutilizable para móvil

Esto NO necesita internet. Todo funciona en local.

## 1) Probar en PC (modo dev)
Requisitos:
- Node.js LTS instalado (Windows/Mac)
- (Windows) PowerShell o CMD

En la carpeta del proyecto:
```bash
npm install
npm start
```

## 2) Crear “ejecutable” Windows (.exe installer)
En Windows:
```bash
npm run dist
```

Salida:
- `dist/Respira Setup *.exe` (instalador NSIS)

Nota:
- El icono del .exe usa `build/icon.ico`. Si no lo pones, Windows pondrá uno genérico.

## 3) Icono
Los PNG de la flor están en `icons/`.
Para Windows installer: necesitas un `.ico`:
- convierte `icons/icon-256.png` a `build/icon.ico` (con cualquier conversor).

## 4) Móvil SIN web (sin hosting)
Hay dos maneras reales:

A) **Como app nativa** (recomendado):
- reutilizas `index.html` y `icons/`
- lo empaquetas con Capacitor a Android (APK) e iOS (IPA).
Esto sigue siendo offline.

B) **Abrir un HTML local**:
- Android: se puede medio bien.
- iOS: es delicado; Safari con `file://` rompe cosas y la “instalación” no va fina.
Por eso la opción A es la seria.

Si quieres, te paso el pack de Capacitor en el siguiente paso.
