# Görsel Kırpma & Boyutlandırma Stüdyosu (Standalone Edition)

CropDen API ile 14 sosyal medya platformu ve biyometrik/vesikalık ölçülerde safe-zone rehberli görsel kırpma.

- **Canlı Demo (GitHub Pages):** https://melihkarasu.github.io/gorsel-boyutlandirici/
- **Ana Proje (Monorepo):** [melihkarasu/VibeCodedApps](https://github.com/melihkarasu/VibeCodedApps)

## Mimari & Gizlilik Özellikleri
- **Sıfır Backend (Zero-Backend):** Tamamen tarayıcı üzerinde çalışır; kullanıcı verileri VibeRuntime üzerinden yalnızca localStorage içinde saklanır.
- **KVKK & GDPR Uyumu:** Google Fonts CDN veya 3. taraf takip betiği içermez; tüm fontlar (vendor/fonts/*.woff2) yerel olarak paketlenmiştir.

## Lokal Çalıştırma
```bash
npx serve .
```
