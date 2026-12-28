# HidroLab — Chem Quest 3D

Website pembelajaran hidrokarbon 3D, dipublikasikan melalui GitHub Pages. Penyimpanan kelas dan hasil tes menggunakan Google Apps Script + Google Sheets.

Misi Detektif sudah dihapus. Materi, builder, mini-game, animasi reaksi, avatar dan penilaian kelas tersedia.

Folder utama berisi website hasil build yang siap ditayangkan. Source React/Vite lengkap beserta tes, Apps Script, dan workflow build terdapat di `ChemQuest_GitHub_AppsScript.zip`. Ekstrak arsip untuk mengembangkan ulang: npm ci, npm test, npm run build. Hasil dist dapat diunggah ke branch ini, atau source lengkap dapat menggantikan hasil build dan dipublikasikan lewat workflow GitHub Actions yang disertakan.

Isi appsScriptUrl pada config.json dengan URL deployment backend /exec. Spreadsheet database tetap privat; endpoint meminta sesi untuk mengakses profil, progres dan hasil tes.
