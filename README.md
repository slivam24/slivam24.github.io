# Šachové aplikace – rozcestník

Úvodní stránka s odkazy na všechny aplikace, krátkým popisem a návodem.
Běží na GitHub Pages: https://slivam24.github.io/

Celá stránka je jeden soubor `index.html` (bez buildu). Novou aplikaci přidáš zkopírováním
jednoho bloku `<article class="card">…</article>` a úpravou textů a odkazů.

Po přejmenování některého repozitáře zkontroluj odkazy. Příkaz pro PowerShell vypíše jen ty, které nefungují:

```powershell
[regex]::Matches((Get-Content index.html -Raw), 'href="(https[^"]+)"') | ForEach-Object { $u = $_.Groups[1].Value; try { [void](Invoke-WebRequest $u -Method Head -UseBasicParsing) } catch { "NEFUNGUJE: $u" } }
```
