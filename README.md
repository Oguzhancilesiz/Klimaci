# Klimaci

Klima ve iklimlendirme firması için kurumsal web sitesi ve içerik yönetim paneli. Sitedeki tüm içerik (sayfalar, hizmetler, projeler, blog, menüler) admin panelinden yönetilir.

## Özellikler

- **İçerik yönetimi:** sayfalar, hizmetler, projeler, markalar, iş ortakları, ekip, referanslar, SSS
- **Blog:** kategori ve etiket desteği
- **Müşteri kazanımı:** randevu talepleri, iletişim mesajları, potansiyel müşteri (lead) takibi, bülten aboneleri
- **SEO:** URL yönlendirme yönetimi, dinamik navigasyon
- **Medya kütüphanesi**, şube/ofis bilgileri, site ayarları
- **Kullanıcı ve rol yönetimi** (ASP.NET Core Identity)

## Teknolojiler

- ASP.NET Core MVC (.NET 9)
- Entity Framework Core + SQL Server
- ASP.NET Core Identity
- Mapster / AutoMapper

## Mimari

```
Klimaci.Entity → Klimaci.Mapping → Klimaci.DAL → Klimaci.Services → Klimaci.WebUI
                       Klimaci.DTO, Klimaci.Core (ortak)
```

Repository + Unit of Work deseni, DTO'lar üzerinden servis katmanı.

## Çalıştırma

```bash
git clone https://github.com/Oguzhancilesiz/Klimaci.git
cd Klimaci
dotnet user-secrets --project Klimaci.WebUI set "Admin:Password" "<admin-sifresi>"
dotnet ef database update --project Klimaci.DAL --startup-project Klimaci.WebUI
dotnet run --project Klimaci.WebUI
```

`appsettings.json` içindeki `REDACTED` değerlerini user-secrets ile verin.
