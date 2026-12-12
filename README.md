# XSLT Polyfill (Map-safe)

Chrome/Edge ekstenzija koja vraća XSLT podršku (uklonjenu iz Chromea od novembra 2026) i radi i na starijim web aplikacijama koje pregaze globalni `Map` (npr. CSCBulb).

Bazirano na [mfreed7/xslt_extension](https://github.com/mfreed7/xslt_extension) v1.0.32 (BSD-3 licenca). Jedina izmjena: na početku `xslt-extension.js` se sačuvaju originalne ugrađene klase (`Map`, `Set`, `WeakMap`, `Promise`, `WebAssembly`…) prije nego što se učita kod stranice. Bez toga original javlja `TypeError: yA.funcWrappers.set is not a function`.

## Instalacija

1. Preuzmi **[XSLT-Polyfill-Map-safe.zip](https://github.com/Elvis112358/xslt-polyfill-map-safe/releases/latest/download/XSLT-Polyfill-Map-safe.zip)** i raspakuj ga (desni klik → Extract All). Dobiješ folder `ext`.
2. U Chromeu otvori `chrome://extensions` (u Edgeu `edge://extensions`).
3. Uključi **Developer mode** (Chrome: gore desno, Edge: lijevi meni).
4. Ako je instalirana stara ekstenzija **XSLT Polyfill**, isključi je ili ukloni.
5. Klikni **Load unpacked** i izaberi folder `ext` (onaj u kojem je `manifest.json`).
6. Otvori aplikaciju i uradi **Ctrl+Shift+R**.

Folder `ext` nemoj brisati ni premještati – Chrome učitava ekstenziju odatle.
