# MY 3D LIBRARY

A personal web library to import, manage and preview 3D files.

## Features
- Import GLB, GLTF, OBJ and STL files (up to 100 MB).
- Browser-side IndexedDB storage.
- Interactive Three.js viewer with orbit, zoom and pan.
- Search, sort, download and delete assets.
- Responsive desktop/mobile layout.

## GitHub Pages
Open **Settings → Pages**. Select **Deploy from a branch**, branch `main`, folder `/(root)`, then save. The page will be published at the repository's GitHub Pages URL after deployment finishes.

## Storage limitation
This version stores models in IndexedDB on the current browser and device only. Clearing browser data may erase the collection. To sync across devices, add a backend with authentication and cloud object storage.

## 2D image to 3D
This version is a model library and viewer. It does not reconstruct 3D geometry from a 2D image. That requires a genuine 3D reconstruction model/service; no such generation is included here.

Three.js is loaded from unpkg CDN, so the viewer needs an internet connection.


## Katalog model terbitan
Model dalam `models/catalog.json` akan dimuat turun dan ditambah ke IndexedDB browser secara automatik apabila website dibuka. Untuk menerbitkan model baharu, tambah fail model (OBJ + MTL jika perlu) dan rekod katalog baharu. Ini menyegerakkan model terbitan daripada repositori; ia bukan sambungan masa nyata terus daripada ChatGPT dan tidak menyegerakkan model import peribadi antara peranti.
