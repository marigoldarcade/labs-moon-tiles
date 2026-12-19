# labs-moon-tiles

Moon photo tiles for the Labs plugin (Moon Walk). Zip split into four parts because GitHub limits files to 100 MB.

Contents after unzip: `moon/photo/manifest.json` and `moon/photo/{0..4}/{x}_{y}.webp` (33,778 tiles, 361 MB).

## Easiest: one-click import (Labs 1.6.41 or later)
WordPress admin > Settings > Labs > "Import world tiles from a link". Paste this link and press Import:

`https://raw.githubusercontent.com/marigoldarcade/labs-moon-tiles/main/`

## Or install on the server by hand (SSH)
```
cd wp-content/uploads
mkdir -p labs-worlds && cd labs-worlds
BASE=https://raw.githubusercontent.com/marigoldarcade/labs-moon-tiles/main
for p in 00 01 02 03; do wget -q $BASE/moon-photo.zip.part$p; done
wget -q $BASE/moon-photo.zip.sha256
cat moon-photo.zip.part* > moon-photo.zip
sha256sum -c moon-photo.zip.sha256
unzip -q moon-photo.zip
rm moon-photo.zip moon-photo.zip.part* moon-photo.zip.sha256
```
Result: `wp-content/uploads/labs-worlds/moon/photo/manifest.json`.
