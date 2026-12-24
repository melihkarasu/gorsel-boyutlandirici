# Görsel Kırpma & Boyutlandırma Stüdyosu (Standalone Edition)

14 sosyal medya platformu ve biyometrik/vesikalık fotoğraf ölçülerinde safe-zone rehberli görsel kırpma ve dönüştürme.

- **Canlı Demo (GitHub Pages):** https://melihkarasu.github.io/gorsel-boyutlandirici/
- **Ana Proje (Monorepo):** [melihkarasu/VibeCodedApps](https://github.com/melihkarasu/VibeCodedApps)
- **API Source:** Cropden Social Media Image Sizes JSON (cropden.com) + HTML5 Canvas (tamamen tarayıcıda)

## Mimari & Gizlilik Özellikleri
- **Sıfır Backend (Zero-Backend):** Tamamen tarayıcı üzerinde çalışır; kullanıcı verileri VibeRuntime üzerinden yalnızca localStorage içinde saklanır.
- **KVKK & GDPR Uyumu:** Google Fonts CDN veya 3. taraf takip betiği içermez; tüm fontlar (vendor/fonts/*.woff2) yerel olarak paketlenmiştir.

## Lokal Çalıştırma
```bash
npx serve .
```

## Lisans

Bu proje [MIT Lisansı](LICENSE) altında açık kaynak olarak paylaşılmıştır.
