# Motorlandia Inventory (Android app)

Ang app na ito ay ang dashboard (`www/index.html`) na naka-wrap sa Android gamit ang Capacitor.
Same pa rin ang Google Apps Script / Google Sheets backend (nasa `CONFIG.scriptUrl` sa loob ng index.html).

## Paano kumuha ng APK
1. I-upload ang LAHAT ng laman ng folder na ito sa GitHub repo. Ang folder ay dapat eksaktong `.github/workflows/build-apk.yml` (walang space sa pangalan).
2. Pumunta sa **Actions > Build Android APK** (tumatakbo sa bawat push sa `main`, o i-click ang *Run workflow*). Mga 5-8 minuto.
3. Buksan ang natapos na run > **Artifacts > Motorlandia-Inventory-apk** > i-download ang zip > ilabas ang `Motorlandia-Inventory.apk`.
4. Ipadala sa cellphone, i-tap, at i-allow ang "Install unknown apps".

## Para may download link sa Releases
```
git tag v1.0
git push origin v1.0
```

## Pag may bagong version ng dashboard
Palitan ang `www/index.html` (ito ang nilalagay sa APK; hindi ang `index.html` sa labas), i-push. Bagong APK ang lalabas.
