# XSLT Polyfill (Map-safe)

Chrome/Edge ekstenzija koja vraća XSLT podršku (uklonjenu iz Chromea od novembra 2026) i radi i na starijim web aplikacijama koje pregaze globalni `Map` (npr. CSCBulb).

Bazirano na [mfreed7/xslt_extension](https://github.com/mfreed7/xslt_extension) v1.0.32 (BSD-3 licenca). Izmjene:

1. Na početku `xslt-extension.js` se sačuvaju originalne ugrađene klase (`Map`, `Set`, `WeakMap`, `Promise`, `WebAssembly`…) prije nego što se učita kod stranice. Bez toga original javlja `TypeError: yA.funcWrappers.set is not a function`.
2. Za stylesheete s `<xsl:output method="xml"/>`, `transformToFragment` vraća prave XML elemente (bez namespacea, s očuvanim velikim/malim slovima, npr. `jqGridDataInput`), kao ugrađeni XSLT u Firefoxu i starom Chromeu. Original ih pretvara u HTML elemente (`JQGRIDDATAINPUT`), pa ih aplikacija ne nađe po imenu.

**Ažuriranje:** preuzmi novi zip, zamijeni stari folder novim i na `chrome://extensions` klikni ↻ (Reload) na ekstenziji.

## Instalacija

1. Preuzmi **[zip s ekstenzijom](https://github.com/Elvis112358/xslt-polyfill-map-safe/archive/refs/heads/main.zip)** i raspakuj ga (desni klik → Extract All). Dobiješ folder `xslt-polyfill-map-safe-main`.
2. U Chromeu otvori `chrome://extensions` (u Edgeu `edge://extensions`).
3. Uključi **Developer mode** (Chrome: gore desno, Edge: lijevi meni).
4. Ako je instalirana stara ekstenzija **XSLT Polyfill**, isključi je ili ukloni.
5. Klikni **Load unpacked** i izaberi folder `xslt-polyfill-map-safe-main` (onaj u kojem je `manifest.json`; ako je unutra još jedan isti folder, izaberi unutrašnji).
6. Otvori aplikaciju i uradi **Ctrl+Shift+R**.

Taj folder nemoj brisati ni premještati – Chrome učitava ekstenziju odatle.
