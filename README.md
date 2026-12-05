# Fırsat Panosu

Sahibinden'de gezdiğim araç ilanlarını emsaline göre değerleyen kişisel panel.

- `index.html` panelin kendisidir (GitHub Pages bu dosyayı yayınlar).
- İlan verileri `veri` dalındaki `veri.json` dosyasında **şifreli** durur (AES-GCM, parolayla). Parola olmadan okunamaz.
- Veriyi bilgisayardaki Chrome eklentisi gönderir; depoya elle dosya eklemeye gerek yok.
