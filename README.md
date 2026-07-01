# StellarPay — Stellar White Belt Level 1

StellarPay, Stellar Testnet üzerinde XLM transferlerini hızlı ve güvenli bir şekilde gerçekleştirmenizi sağlayan bir Web3 dApp'tir. Freighter cüzdan entegrasyonu ile cüzdanınızı bağlayabilir, bakiyenizi görüntüleyebilir ve testnet üzerinde XLM gönderebilirsiniz.

**Canlı Demo:** https://yusufedali7.github.io/stellar-white-belt-level-1/

**GitHub Repo:** https://github.com/yusufedali7/stellar-white-belt-level-1

## White Belt Gereksinimleri

| Gereksinim | Durum | Açıklama |
|---|---|---|
| Freighter cüzdan kurulumu | ✅ | Freighter uzantısı ile çalışır |
| Stellar Testnet | ✅ | Horizon testnet + Freighter testnet |
| Cüzdan bağlama | ✅ | `connectWallet()` — Freighter `requestAccess` |
| Cüzdan çıkış | ✅ | `disconnectWallet()` — oturumu temizler |
| XLM bakiyesi çekme | ✅ | Horizon `loadAccount` ile native balance |
| Bakiye UI'da gösterim | ✅ | Cüzdan kartında anlık bakiye |
| Testnet XLM transferi | ✅ | `Operation.payment` + Freighter imza |
| Başarı / hata geri bildirimi | ✅ | Yeşil/kırmızı bildirim kutuları |
| Transaction hash | ✅ | Hash + Stellar.expert explorer linki |
| Deploy edilmiş uygulama | ✅ | GitHub Pages üzerinde yayında |

## Özellikler

- **Cüzdan Bağlantısı**: Freighter ile tek tıkla bağlanma/çıkış
- **Bakiye Görüntüleme**: Anlık XLM bakiye takibi (10 saniyede bir otomatik güncelleme)
- **XLM Transferi**: Testnet üzerinde güvenli XLM gönderimi
- **İşlem Geri Bildirimi**: Başarı/hata durumları + transaction hash + explorer linki
- **Form Validasyonu**: Adres formatı, miktar ve minimum rezerv kontrolü
- **Hızlı Miktar Seçimi**: %25, %50, %75, Maks butonları
- **Unfunded Hesap Desteği**: Aktif olmayan hesaplar için Friendbot yönlendirmesi

## Teknolojiler

| Teknoloji | Açıklama |
|---|---|
| [Vite](https://vite.dev/) | Build tool |
| [React 19](https://react.dev/) | UI framework |
| [TypeScript](https://www.typescriptlang.org/) | Type safety |
| [Tailwind CSS v4](https://tailwindcss.com/) | Styling |
| [Framer Motion](https://www.framer.com/motion/) | Animasyonlar |
| [@stellar/stellar-sdk](https://github.com/stellar/js-stellar-sdk) | Stellar ağ işlemleri |
| [@stellar/freighter-api](https://github.com/stellar/freighter-api) | Freighter cüzdan entegrasyonu |

## Ön Gereksinimler

- [Node.js](https://nodejs.org/) (v18 veya üzeri)
- [Freighter Wallet](https://freighter.app/) tarayıcı uzantısı
- Freighter'da **Testnet** ağının seçili olması

## Kurulum ve Çalıştırma

```bash
git clone https://github.com/yusufedali7/stellar-white-belt-level-1.git
cd stellar-white-belt-level-1
npm install
npm run dev
```

Tarayıcınızda `http://localhost:5173` adresini açın.

Production build:

```bash
npm run build
npm run preview
```

## Kullanım

1. [freighter.app](https://freighter.app/) adresinden Freighter uzantısını yükleyin
2. Freighter ayarlarından ağı **Testnet** olarak seçin
3. **Cüzdanı Bağla** butonuna tıklayın
4. İlk kez kullanıyorsanız [Stellar Friendbot](https://laboratory.stellar.org/#friendbot) ile test XLM alın
5. Alıcı adresini ve miktarı girerek **XLM Gönder** butonuna basın
6. Freighter'da işlemi onaylayın
7. Başarılı işlem sonrası transaction hash'i Stellar.expert üzerinden görüntüleyin

## Ekran Görüntüleri

### Cüzdan Bağlı Değil (Portal Kilitli)

![Wallet Disconnected](./screenshots/disconnected.png)

### Cüzdan Bağlı — Bakiye Görüntüleme

![Wallet Connected](./screenshots/connected.png)

### XLM Transferi — Freighter Onayı

![Transaction Success](./screenshots/transaction-success.png)

### İşlem Sonucu — Transaction Hash

![Transaction Result](./screenshots/transaction-result.png)

## Proje Yapısı

```
stellar-white-belt-level-1/
├── index.html
├── vite.config.ts
├── package.json
├── .github/workflows/deploy.yml
├── screenshots/
├── src/
│   ├── main.tsx
│   ├── index.css
│   ├── App.tsx
│   └── hooks/
│       └── useStellar.ts
└── README.md
```

## Mimari

```
App.tsx (UI Layer)
  └── useStellar.ts (Business Logic)
        ├── Freighter API → Cüzdan bağlantısı & imzalama
        └── Stellar SDK → Bakiye sorgulama & transfer
```

## Ağ Bilgileri

- **Ağ**: Stellar Testnet
- **Horizon URL**: `https://horizon-testnet.stellar.org`
- **Explorer**: [Stellar Expert (Testnet)](https://stellar.expert/explorer/testnet)
- **Faucet**: [Stellar Friendbot](https://laboratory.stellar.org/#friendbot)
