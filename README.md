# Tospann – oppdateringer

Appen (Android 2.0.0 og nyere) sjekker `version.json` her og laster ned `index.html` automatisk.

**Ny versjon ut:**
1. Bytt ut `index.html` med den nye appen (må inneholde `const WEB_VER = N;`).
2. I `version.json`: øk `version` til N og sett `sha256` til `sha256sum index.html`.
3. Commit og push. Telefonene henter den innen noen timer, eller med en gang via Mer → Oppdateringer → Se etter.

`Tospann.apk` er bare for førstegangsinstallasjon eller når selve Android-skallet endres (`minNative`).
Ingen nøkler eller data ligger her – Supabase-oppsettet legges inn i appen.
