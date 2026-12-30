# Merhaba, ben Hakan Şen

Uzun yıllardır yazılım geliştiriyorum. 2024'ten beri [Softviser Yazılım](https://softviser.com.tr) bünyesinde çalışıyorum; kurumların ve işletmelerin yazılım ihtiyaçlarına çözüm üretiyoruz.

Web uygulamaları, Windows masaüstü araçları, sistem ve ağ yönetimi yazılımları ve ERP entegrasyonları geliştiriyorum.

## Ürünler ve projeler

| Proje | Ne yapar |
|---|---|
| [Kairo](https://kairotrack.com) | Ekipler için otomatik zaman takibi. Tuş kaydı tutmaz, ekran görüntüsü almaz. |
| [Kairo İK](https://www.kairoik.com) | İzin, vardiya, giriş-çıkış, fazla mesai ve bordroyu Türkiye mevzuatına göre tek yerde toplar. |
| [Pentago Online](https://pentago.online) | Bilgisayara ya da gerçek oyunculara karşı oynanan strateji ve zekâ oyunu. |
| [portmole](https://portmole.com) | Softviser'de geliştirdiğimiz, yerel bir portu internete açan geliştirici tüneli. Terminalden ya da kodlama araçlarından kullanılır. [İstemcisi açık kaynak](https://github.com/portmole/portmole). |
| [Last Z Auto Helper](https://hakansen.github.io/lastz-auto-helper/) | Last Z oyunu için Windows yardımcısı. |

## Açık kaynak projelerim

Açık kaynak projelerimi [Softviser](https://github.com/softviser) hesabı altında paylaşıyorum. iyi diliyle yazdıklarım ise bu hesapta.

### Geliştirici ve sistem araçları

| Proje | Ne yapar | Teknoloji |
|---|---|---|
| [port-killer](https://github.com/softviser/port-killer) | Hangi programın hangi portu dinlediğini gösterir, takılı kalan geliştirme sunucularını tek tıkla kapatır. | C#, .NET 8 |
| [port-gozcusu](https://github.com/softviser/port-gozcusu) | Yerel ağdaki açık portları tarar, değişiklik olduğunda bildirim verir. | C# |
| [windowtrace](https://github.com/softviser/windowtrace) | Windows'ta açılıp kapanan her pencereyi hangi programın açtığını gösterir. | C# |
| [log-okur](https://github.com/softviser/log-okur) | Yüzlerce MB'lık log dosyalarını belleğe yüklemeden açar, filtreler ve canlı izler. | C# |

### Sunucu ve veritabanı

| Proje | Ne yapar | Teknoloji |
|---|---|---|
| [sql-yedekci](https://github.com/softviser/sql-yedekci) | SQL Server veritabanlarını zamanlanmış olarak yedekler, sıkıştırır ve geri yükler. | C#, SQL Server |
| [easy-ssl-installer-iis](https://github.com/softviser/easy-ssl-installer-iis) | IIS'e SSL sertifikası kurar, HTTPS bağlamalarını tek pencereden günceller. | PowerShell, WinForms |

### Görüntü ve belge

| Proje | Ne yapar | Teknoloji |
|---|---|---|
| [stitchshot](https://github.com/softviser/stitchshot) | Birden fazla ekran görüntüsünü tek bir uzun görselde birleştirir. | C#, Avalonia |
| [fis-ocr](https://github.com/softviser/fis-ocr) | Yazar kasa fişlerini yerel yapay zekâ modelleriyle okuyup JSON'a çevirir. | Python, Ollama |

### iyi dili ve kilim

[iyi](https://iyi.dev) bir programlama dili, [kilim](https://github.com/Tuntii/kilim) de bu dilin arayüz kütüphanesi.

| Proje | Ne yapar | Teknoloji |
|---|---|---|
| [kilim-winlook](https://github.com/hakansen/kilim-winlook) | kilim uygulamalarına Windows görünümü kazandıran bileşenler: tema, gruplu tablo, iletişim kutusu, tepsi simgesi, para girişi. | iyi, kilim |
| [Yokla](https://github.com/hakansen/iyi-yokla) | HTTP API'lerini denemek için Windows programı. OpenAPI ve Swagger tanımını okur, token'ı girişten sonra kendisi alır, istekleri art arda çalıştırır. | iyi, kilim |
| [Silkele](https://github.com/hakansen/iyi-silkele) | Eski projelerde kalan `node_modules`, `target`, `bin` gibi klasörleri bulup Geri Dönüşüm Kutusu'na taşır. | iyi, kilim |
| [Tarif](https://github.com/hakansen/iyi-tarif) | iyi ile yazılan API'ler için, üzerinden istek gönderilebilen belge sayfası. [Canlı demo](https://hakan.sen.com.tr/tarif/). | iyi |
| [port-killer-iyi](https://github.com/hakansen/port-killer-iyi) | port-killer'ın iyi diliyle yeniden yazılmış hâli. Kurulum gerektirmeyen 2,2 MB'lık tek dosya. | iyi, kilim |
| [kilim](https://github.com/Tuntii/kilim) | Tuntii'nin projesi. Maskeli metin ve para girişi alanıyla [katkıda bulundum](https://github.com/Tuntii/kilim/pull/286). | iyi |

## Kullandığım teknolojiler

Bu liste açık kaynak projelerimin yanında, kaynak kodu kapalı işlerimi de kapsıyor.

| Alan | Teknolojiler |
|---|---|
| Diller | TypeScript, JavaScript, C#, Python, PHP, Go, SQL, PowerShell, iyi |
| Backend | Node.js, NestJS, Express, Fastify, Socket.IO, BullMQ |
| Frontend | React, Next.js, Vue, Quasar, Vite, Tailwind CSS, Bootstrap, MUI |
| Masaüstü ve mobil | .NET, WinForms, Avalonia, Electron, React Native (Expo) |
| Veritabanı | SQL Server, PostgreSQL, MySQL, MongoDB, SQLite, Redis, Elasticsearch |
| ORM ve CMS | Prisma, Knex, Payload CMS, Sanity |
| Altyapı | Docker, GitHub Actions, Caddy, IIS, OpenStack |
| Ağ ve izleme | SNMP, eBPF/XDP, SSH tünelleme |
| Test | Playwright, Vitest, xUnit |

## Kurumsal deneyim

- **Nebim V3 ERP:** ERP ve üretim modülleri için web arayüzleri, Integrator entegrasyonları ve SQL raporları.
- **Entegrasyon:** REST ve SOAP servisleriyle sistemler arası veri senkronizasyonu.
- **Veritabanı:** Performans iyileştirme, büyük veri kümeleri ve karmaşık sorgular.
- **Sunucu izleme:** OpenStack Gnocchi ve Keystone üzerinden birden fazla sunucunun metriklerini toplama.

## İletişim

Yazılım ihtiyaçlarınız için [Softviser](https://softviser.com.tr/iletisim) üzerinden iletişime geçebilirsiniz. Bana doğrudan hakansen{at}gmail.com adresinden ulaşabilirsiniz.

Açık kaynak projelerle ilgili hata ve önerileriniz için ilgili repoda issue açabilirsiniz.
