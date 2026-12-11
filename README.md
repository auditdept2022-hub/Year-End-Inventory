# Motorlandia Inventory (Android app)

Ang app na ito ay ang dashboard (`www/index.html`) na naka-wrap sa Android gamit ang Capacitor.
Same pa rin ang Google Apps Script / Google Sheets backend (nasa `CONFIG.scriptUrl` sa loob ng index.html).

## Paano kumuha ng APK
1. Gumawa ng bagong GitHub repo, i-upload ang LAHAT ng laman ng folder na ito (kasama ang `.github`).
2. Pumunta sa **Actions > Build Android APK** (automatic tumatakbo sa bawat push sa `main`, o i-click ang *Run workflow*). Mga 5 minuto.
3. Buksan ang natapos na run > **Artifacts > Motorlandia-Inventory-apk** > i-download ang zip > ilabas ang `Motorlandia-Inventory.apk`.
4. Ipadala sa cellphone, i-tap, at i-allow ang "Install unknown apps". Tapos na.

## Para may download link sa Releases
```
git tag v1.0
git push origin v1.0
```
Ilalagay ng workflow ang APK sa **Releases** page ng repo, kung saan pwede mong ibigay ang link sa mga checker.

## Pag may bagong version ng dashboard
Palitan lang ang `www/index.html`, i-push. Bagong APK ang lalabas. (I-uninstall muna ang luma kung hindi mag-update.)

## Notes
- Debug-signed APK ito: ok para sa internal install sa phones ng team. Hindi ito para sa Play Store.
- Kailangan ng internet para mag-sync sa Google Sheets; ang naka-queue na saves ay nare-retry pag may signal na.
- Palitan ang logo: i-edit ang `resources/logo.svg`, i-export bilang 1024x1024 `resources/icon.png`.
