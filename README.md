# ERP Cari Hesap ve Alacak Yaşlandırma Analizi (Power Query & Power BI)

Bu proje, ERP sistemlerinden (Logo, Mikro, SAP vb.) dışa aktarılan ham ve düzensiz cari hareket verilerinin **Power Query (ETL)** ile temizlenip **Power BI** üzerinde etkileşimli finansal yönetim raporuna dönüştürülmesini kapsamaktadır.

## Dashboard Önizleme
![Dashboard](dashboard.png)

## Yapılan İşlemler ve Teknik Kazanımlar
* **Veri Temizleme (ETL - Power Query):** Eksik cari kodlu hatalı kayıtların filtrelenmesi, `Trim` ve `UPPERCASE` fonksiyonları ile müşteri unvanlarının standartlaştırılması, metin formatındaki para birimi değerlerinin bölgesel ayar (`Turkish - Turkey`) kullanılarak ondalık sayıya dönüştürülmesi.
* **DAX Finansal Ölçüler (Measures):** `CALCULATE` ve `SUM` fonksiyonları ile **Toplam Fatura**, **Toplam Tahsilat** ve net **Cari Bakiye** hesaplamaları.
* **Alacak Yaşlandırma (Aging Analysis):** `DATEDIFF` ve `SWITCH` fonksiyonları ile vade tarihine göre gecikme gün sayısının hesaplanması ve risk gruplarının (`Vadesi Gelmemiş`, `31-60 Gün Gecikmiş`, `60+ Gün Kritik Gecikme`) oluşturulması.
* **Etkileşimli Raporlama:** Müşteri bazlı dilimleyici (Slicer), cari bakiye detay tablosu ve tahsilat/alacak oranı halka grafiği ile finansal risk takibi.
