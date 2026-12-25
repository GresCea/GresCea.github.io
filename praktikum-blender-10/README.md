# Praktikum 10 — Blender Materials, UV & Texturing

| Nama | NRP | Kelas |
| --- | --- | --- |
| Joaquin Fairuz Nawfal Ismono | 5025241106 | B |
| Hasan Abdurrahman | 5025241114 | B |

## Nama Asset
Sci-Fi Mechanical Crate (`Crate.001`)

## Deskripsi Asset
Aset 3D *hard-surface* berbentuk kotak penyimpanan mekanis futuristik (*sci-fi crate*) untuk kebutuhan prop/aset game. Asset memiliki bodi utama kokoh, panel cekung (*recessed panel*), bingkai pelindung sudut (*bumper*), pegangan (*handle*), serta detail *latch*, *hinge*, dan panel samping modular. Pada file `CrateScene.blend`, asset utama berada pada object `Crate.001` dengan UV map `UVMap`, 514 face, dan 416 edge bertanda seam.

## Strategi Seam
- Seam ditempatkan pada batas panel, sudut keras (*hard edge*), area belakang/bawah, serta pertemuan bidang dengan orientasi atau material berbeda.
- Bagian atas (`Top`), bawah (`Bot`), samping (`Side`), dan area uji checker (`Material`) dipisahkan agar setiap bidang dapat dibuka menjadi island yang relatif datar.
- Area detail yang terlihat dari depan sebisa mungkin tidak dipotong seam agar garis potong tidak mengganggu tampilan visual utama.
- Total terdapat 416 edge seam yang membentuk 62 UV island.

## Jumlah/Jenis UV Island Utama
- Total: **62 UV island** pada `Crate.001` dengan satu UV map (`UVMap`).
- Jenis island utama:
  - Island panel besar untuk permukaan atas material `Top` (207 face) dan bawah material `Bot` (253 face).
  - Island berbentuk strip/memanjang untuk sisi dan detail panel material `Side` (52 face).
  - Island kecil untuk area material `Material` (2 face) yang menggunakan texture `UV_Checker`.
- Sebaran ukuran island bervariasi; island terbesar mencakup 91 face, diikuti island berukuran 49, 21, dan serangkaian island kecil untuk detail/bevel.

## Masalah UV yang Ditemukan
- Jumlah island (62) cukup banyak untuk asset hard-surface, sehingga ada risiko island kecil sulit diatur dan texel density-nya tidak konsisten.
- Seam sebanyak 416 edge berpotensi memecah bidang menjadi terlalu banyak potongan jika tidak dikelola dengan baik.
- Material `UV_Checker` baru terpasang pada 2 face melalui slot `Material`, sehingga pengecekan checker/distortion pada seluruh permukaan asset belum tercakup.
- Material `Top`, `Bot`, dan `Side` masih menggunakan warna solid/procedural dan belum memakai texture map PBR image, sehingga kecocokan orientasi UV terhadap Base Color/Roughness/Metallic/Normal map final belum dapat diperiksa menyeluruh.
- Material slot `Gap` tersedia tetapi belum digunakan oleh face.

## Cara Memperbaiki Distortion
1. Terapkan material checker (`UV_Checker`) atau checker sementara ke seluruh permukaan asset agar stretching/compression dapat terlihat jelas.
2. Periksa kembali seam pada batas panel dan hard edge; tambahkan atau pindahkan seam bila ada area yang tertarik.
3. Lakukan `Unwrap` ulang setelah perbaikan seam.
4. Sesuaikan skala dan rotasi UV island agar proporsional terhadap bentuk permukaan 3D.
5. Lakukan `Pack Islands` dengan margin yang memadai dan hindari menumpuk island tanpa alasan.
6. Bandingkan ukuran pola checker pada seluruh permukaan untuk memastikan texel density relatif konsisten.

## Strategi Texel Density
- Menggunakan checker sebagai acuan visual perbandingan ukuran detail antar-permukaan.
- Area utama seperti panel depan/top dijaga memiliki texel density relatif konsisten; area detail hero seperti panel atau label boleh mendapat alokasi UV sedikit lebih besar secara sengaja.
- Island kecil dikelompokkan dan diatur skalanya agar tidak terlalu kecil/terlalu besar dibanding panel utama.
- Packing diatur dengan margin antar-island agar tidak menempel dan mengurangi risiko *texture bleeding*.

## Texture Maps yang Digunakan
| Material / Bagian | Map / Node | Keterangan |
| --- | --- | --- |
| `Material` (2 face) | `UV_Checker` — Image Texture 1024×1024 | Texture checker sementara untuk evaluasi UV; terhubung ke Base Color Principled BSDF melalui `Texture Coordinate (UV) → Mapping → Image Texture` |
| `Top` | Base Color solid merah + `Noise Texture` → `Bump` | Warna merah `(0.8, 0.0109, 0.0147)`; noise scale 300, detail 2, Bump strength 1.0 |
| `Bot` | Base Color solid gelap + `Noise Texture` → `Bump` | Warna gelap `(0.01, 0.0009, 0.0011)`; noise scale 300, detail 10, Bump strength 0.8 |
| `Side` | Base Color solid gelap + `Noise Texture` → `Bump` | Warna `(0.0469, 0.0383, 0.0437)`; noise scale 300, detail 10, Bump strength 0.8 |
| `Gap` | Base Color hitam solid | Roughness 0.5; belum ada face yang menggunakan slot ini |

Catatan: asset saat ini belum memiliki image map final untuk Base Color, Roughness, Metallic, Normal, maupun Emission.

## Color Space Setiap Map
- `UV_Checker`: **sRGB** — image checker untuk tampilan warna/evaluasi visual.
- `Noise Texture` pada `Top`, `Bot`, `Side`: procedural texture (bukan image map), digunakan sebagai input height pada node `Bump`.
- Jika texture map PBR ditambahkan kemudian, ketentuan color space-nya:
  - Base Color: **sRGB**
  - Roughness: **Non-Color**
  - Metallic: **Non-Color**
  - Normal: **Non-Color**

## Bagian Metal
- Secara desain, bodi, bingkai, handle, latch, dan hinge mechanical crate merupakan bagian yang berkarakter logam/cat metal.
- Pada material scene saat ini, seluruh material (`Top`, `Bot`, `Side`, `Gap`, `Material`) menggunakan `Metallic = 0` dan belum memiliki Metallic Map. Oleh karena itu pemisahan area metal dan non-metal belum diterapkan pada shading.

## Bagian Non-Metal
- Seluruh permukaan crate saat ini dirender sebagai non-metal karena nilai Metallic masih 0.
- Area cat merah pada `Top`, bodi gelap `Bot`/`Side`, celah hitam `Gap`, dan area checker `Material` belum dipisahkan dengan Metallic Map.

## Bagian Emission
- Belum ada area emission yang diaktifkan pada `Crate.001`.
- Seluruh material crate memiliki `Emission Strength = 0`, tanpa Emission Map.
- Rencana pengembangan: menambahkan aksen emissive kecil pada area indikator/LED/panel depan bila diperlukan, dengan area UV yang terkontrol agar emission tidak mempengaruhi seluruh permukaan.

## Normal Detail
- Detail permukaan halus pada material `Top`, `Bot`, dan `Side` menggunakan node prosedural `Noise Texture → Bump → Normal` pada Principled BSDF, bukan geometry tambahan.
- Nilai detail: `Top` menggunakan Bump strength 1.0; `Bot` dan `Side` menggunakan Bump strength 0.8.
- Material `Material` dan `Gap` belum memiliki koneksi normal/bump.
- Belum ada Image Texture Normal Map yang melalui node `Normal Map`; detail normal masih berupa prosedural Bump.

## Challenge yang Dikerjakan
- **Challenge A — Multi-Material Surface**: `Crate.001` menggunakan beberapa material (`Top`, `Bot`, `Side`, `Material`, dan slot `Gap`) untuk membedakan karakter permukaan atas, bawah, samping, dan area uji checker.
- **Challenge H — Normal Detail (implementasi awal)**: detail permukaan pada `Top`, `Bot`, dan `Side` dibuat dengan `Noise Texture` dan `Bump` agar tidak menambah geometry, meskipun belum menggunakan Normal Map image.
- **Challenge Modeling Pertemuan 9 (fondasi asset)**:
  - **Challenge A — Symmetric Prop**: penggunaan `Mirror Modifier` pada sumbu X untuk membentuk bodi simetris.
  - **Challenge D — Advanced Paneling**: kombinasi `Loop Cut`, `Inset`, dan `Extrude` untuk panel bertingkat.
  - **Challenge E — Knife Detail**: `Knife Tool` mode *Cut Through* untuk memotong bodi utama.
  - **Challenge G — Modular Asset**: pemisahan komponen crate secara terstruktur.
  - **Challenge H — Precision Modeling**: penggunaan tampilan orthographic, numeric transform, dan snapping.

## Kendala
- Jumlah seam dan island pada `Crate.001` banyak (416 seam edge, 62 island), sehingga rawan menimbulkan island kecil dan ketidakseragaman texel density.
- Material checker baru mencakup 2 face, sehingga evaluasi distortion seluruh permukaan belum lengkap.
- Sebagian besar material masih berupa warna solid/procedural, belum berupa PBR image map lengkap.
- Bagian metal dan non-metal belum dipisahkan melalui Metallic Map; seluruh material masih `Metallic = 0`.
- Area emission belum dibuat, dan slot `Gap` belum terpakai.

## Solusi
- Melakukan pemeriksaan checker pada seluruh face, merapikan seam di batas panel/hard edge, lalu `Unwrap` dan `Pack Islands` dengan margin.
- Menyusun ulang skala island agar texel density konsisten, terutama pada island kecil dan area panel utama.
- Melengkapi material PBR dengan Base Color, Roughness, Metallic, dan Normal Map menggunakan color space yang sesuai (Base Color sRGB; Roughness/Metallic/Normal Non-Color), serta node `Normal Map` untuk normal image map.
- Menggunakan Metallic Map untuk memisahkan area cat non-metal dan area metal yang terlihat.
- Menambahkan emission pada area kecil yang relevan (indikator/LED) bila diperlukan dan merapikan slot material yang belum digunakan.

## Screenshot
![Render Scene](Screenshot.png)