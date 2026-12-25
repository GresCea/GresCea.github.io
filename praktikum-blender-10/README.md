# Praktikum 10 — Blender Materials, UV & Texturing

| Nama | NRP | Kelas |
| --- | --- | --- |
| Joaquin Fairuz Nawfal Ismono | 5025241106 | B |
| Hasan Abdurrahman | 5025241114 | B |

## Nama Asset
Metal Tool Chest (dengan object pendukung `Crate.001`)

## Deskripsi Asset
Asset hard-surface berupa kotak perkakas logam berwarna merah dengan tutup berengsel, kunci, dua handle samping, dan engsel. Scene `CrateScene.blend` juga memuat `Crate.001` sebagai object pendukung untuk pengujian UV/checker serta komponen widget (`wdg_*`) yang tidak memiliki material. Material utama memakai Principled BSDF dengan texture map PBR 1K.

## Strategi Seam
- Pada `Crate.001`, seam ditempatkan mengikuti batas panel dan sudut keras (hard edge), area belakang/bawah, serta pertemuan antara top, bottom, side, dan gap. Total terdapat 416 edge bertanda seam yang menghasilkan 62 UV island.
- Pada `metal_tool_chest`, UV layout hasil asset sumber dipertahankan (175 UV island) tanpa penandaan seam manual tambahan, karena texture PBR sudah dipetakan ke layout tersebut. Seam manual tidak diperlukan selama mapping dan arah tekstur sudah konsisten.

## Jumlah/Jenis UV Island Utama
- `Crate.001`: 62 UV island utama, terdiri dari kelompok face panel atas, bawah, samping, dan gap yang dipisahkan pada batas keras.
- `metal_tool_chest`: 175 UV island dari layout UV asset sumber, mencakup bodi, tutup, laci/panel depan, handle, engsel, dan kunci.

## Masalah UV yang Ditemukan
- `metal_tool_chest` memiliki jumlah island cukup banyak (175) dan tanpa seam manual, sehingga audit distortion dan texel density perlu dilakukan dengan teliti menggunakan texture map/checker.
- `Crate.001` memiliki 416 edge seam dan 62 island; jika tidak diatur dengan baik berisiko menimbulkan island terlalu terfragmentasi atau margin antar-island terlalu rapat.
- `Crate.001` masih menggunakan material prosedural/noise pada beberapa slot (`Top`, `Bot`, `Side`) dan material `UV_Checker` untuk evaluasi, bukan texture map PBR final.

## Cara Memperbaiki Distortion
1. Mengevaluasi UV dengan checker texture (`UV_Checker`) untuk melihat stretching/compression.
2. Memeriksa kembali penempatan seam pada hard edge, sudut, area belakang, dan batas panel; seam yang kurang tepat diperbaiki lalu dilakukan Unwrap ulang.
3. Menyesuaikan skala dan rotasi UV island agar proporsional terhadap permukaan 3D.
4. Melakukan Pack Islands dengan margin yang cukup untuk mengurangi risiko texture bleeding.
5. Membandingkan ukuran checker pada beberapa area untuk memastikan texel density relatif konsisten.

## Strategi Texel Density
- Menggunakan checker untuk membandingkan ukuran pola pada permukaan depan, samping, atas, dan bawah.
- Menjaga texel density relatif konsisten di seluruh area utama. Area hero/fokus seperti panel depan dan area kunci boleh memiliki alokasi UV sedikit lebih besar jika detail perlu lebih terbaca.
- UV layout `metal_tool_chest` dipertahankan konsisten dengan texture PBR 1K agar detail map tetap proporsional.

## Texture Maps yang Digunakan
| Object/Material | Map | File / Node | Keterangan |
| --- | --- | --- | --- |
| `metal_tool_chest` | Base Color | `metal_tool_chest_diff_1k.jpg` (`Image Texture`, label Base Color) | Warna cat merah, kotoran, dan detail permukaan |
| `metal_tool_chest` | Roughness | `metal_tool_chest_rough_1k.exr` (`Image Texture.002`, label Roughness) | Variasi kekasaran permukaan |
| `metal_tool_chest` | Metallic | `metal_tool_chest_metal_1k.exr` (`Image Texture.001`, label Metallic) | Pemisah area logam dan non-logam |
| `metal_tool_chest` | Normal | `metal_tool_chest_nor_gl_1k.exr` (`Image Texture.003`, label Normal) → `Normal Map` | Detail goresan, panel, dan tekstur permukaan |
| `Crate.001` | Checker / Base Color sementara | `UV_Checker` (generated image) | Material `Material` untuk evaluasi UV/checker |
| `Crate.001` | Procedural noise bump/detail | `Noise Texture` → `Bump` | Material `Top`, `Bot`, `Side` |
| `Plane` | Procedural noise color | `Noise Texture` → `Color Ramp` → Base Color | Material lantai |

## Color Space Setiap Map
- Base Color (`metal_tool_chest_diff_1k.jpg`): **sRGB**
- Roughness (`metal_tool_chest_rough_1k.exr`): **Non-Color**
- Metallic (`metal_tool_chest_metal_1k.exr`): **Non-Color**
- Normal (`metal_tool_chest_nor_gl_1k.exr`): **Non-Color**
- Checker `UV_Checker`: **sRGB** (texture warna sementara untuk evaluasi visual)
- Data prosedural/noise pada material lain tidak menggunakan Image Texture, sehingga tidak bergantung pada color space image.

## Bagian Metal
- Bagian metal ditentukan melalui **Metallic Map** yang terhubung ke input Metallic Principled BSDF pada material `metal_tool_chest`.
- Area seperti laci/panel logam, handle, engsel, kunci, dan bagian aus/goresan tampil sebagai logam sesuai nilai map, lalu diperkuat dengan Roughness Map dan Normal Map.

## Bagian Non-Metal
- Area cat merah pada bodi `metal_tool_chest` merupakan bagian non-metal/painted surface sesuai Metallic Map.
- Material `Crate.001` (`Top`, `Bot`, `Side`, `Gap`, `Material`), material `Floor`, serta widget tanpa material tidak menggunakan Metallic Map (Metallic = 0).

## Bagian Emission
- Belum ada area emission yang diaktifkan pada material utama. Principled BSDF `metal_tool_chest` memiliki Emission Strength = 1.0, tetapi Emission Color masih hitam dan tidak terhubung ke Emission Map, sehingga tidak memancarkan cahaya.
- Jika dilanjutkan, area emission dapat ditambahkan sebagai aksen kecil (misalnya indikator/lampu pada panel) melalui Emission Color/Emission Strength atau Emission Map dengan area UV yang terkontrol.

## Normal Detail
- Material `metal_tool_chest` menggunakan Normal Map node dengan Strength = 1.0.
- Alur node: `Image Texture.003` (`metal_tool_chest_nor_gl_1k.exr`, Non-Color) → `Normal Map` → input `Normal` Principled BSDF.
- Detail goresan, garis panel, dan tekstur halus lainnya disampaikan melalui Normal Map tanpa menambah geometry.

## Challenge yang Dikerjakan
- **Challenge A — Multi-Material Surface**: `Crate.001` menggunakan beberapa material (`Material`, `Top`, `Bot`, `Gap`, `Side`) pada satu asset, sementara komponen tool chest menggunakan material PBR `metal_tool_chest`.
- **Challenge F — Metal + Painted Surface**: material `metal_tool_chest` memisahkan painted non-metal area dan exposed metallic area menggunakan Metallic Map, didukung Base Color dan Roughness Map.
- **Challenge H — Normal Detail**: detail kecil permukaan (goresan, panel, tekstur halus) ditambahkan melalui Normal Map, bukan geometry tambahan.

## Kendala
- `metal_tool_chest` merupakan asset dengan UV layout sumber berisi 175 island dan tanpa seam manual, sehingga sulit mengubah seam tanpa merusak kesesuaian dengan texture PBR.
- `Crate.001` memiliki seam dan island yang banyak (416 seam edge, 62 island) sehingga rawan terlalu terfragmentasi jika seam tidak dikelola.
- Texture pada `metal_tool_chest` masih berupa file eksternal di folder `metal_tool_chest_1k.blend/textures`, sehingga berisiko missing texture jika lokasi file berubah.
- Bagian emission dan beberapa material `Crate.001` belum berupa PBR image map final.

## Solusi
- Mempertahankan UV layout asset `metal_tool_chest` agar tetap cocok dengan Base Color, Roughness, Metallic, dan Normal Map; pemeriksaan kualitas UV dilakukan dengan melihat konsistensi hasil map.
- Mengevaluasi `Crate.001` dengan checker, merapikan seam pada batas panel/hard edge, lalu melakukan Unwrap dan Pack Islands dengan margin.
- Memastikan color space tiap map benar: Base Color sRGB; Roughness, Metallic, dan Normal Non-Color.
- Menyimpan folder texture bersama file `.blend` dan disarankan melakukan **Pack Resources** agar texture tidak hilang saat file dipindahkan.
- Menambahkan emission dan/atau map sederhana pada area yang relevan bila diperlukan sebelum tahap Lighting, Camera & Rendering.

## Screenshot
![Render Scene](Screenshot.png)
