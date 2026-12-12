# Gastos

Registro rápido de gastos e ingresos. Todo se guarda en el celular (sin servidor, sin cuenta).

## 1. Probar en el navegador
```bash
npx serve www     # abre http://localhost:3000
```

## 2. Publicar en GitHub Pages (para abrirla desde el iPhone)
1. Sube este repo a GitHub (rama `main`).
2. Settings → Pages → Source: **GitHub Actions**.
3. Al terminar el workflow "Publicar en GitHub Pages", abre la URL en **Safari** del iPhone.
4. Compartir → **Añadir a pantalla de inicio**. Queda como app, funciona sin internet.

## 3. Generar el .ipa
Actions → **Generar .ipa (sin firmar)** → Run workflow → descarga el artefacto `Gastos-ipa`.
El .ipa sale **sin firmar**: iOS no lo instala directamente. Fírmalo e instálalo con
Sideloadly o AltStore usando tu Apple ID (con cuenta gratuita dura 7 días; con
Apple Developer de pago, un año o vía TestFlight).

## Datos
Se guardan en `localStorage` del dispositivo (clave `gastos.v1`).
