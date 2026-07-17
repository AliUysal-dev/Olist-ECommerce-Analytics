Olist Brezilya E-Ticaret Veri Analizi ve Raporu

Bu çalışma, Brezilya pazarının lojistik ve satış verilerini içeren Olist veri setinin veri modelleme ve iş analitiği süreçlerini kapsamaktadır. Proje kapsamında 112.650 sipariş satırı temizlenmiş, ilişkilendirilmiş ve raporlanmıştır[cite: 1].
Genel Performans Göstergeleri

- Toplam Ciro: 1.359.164.370 TL[cite: 1]
- Toplam Sipariş: 112.650 Adet
- Toplam Lojistik Gideri: 225.190.954 TL
- Ortalama Müşteri Memnuniyeti: 4.10 / 5.0[cite: 1]

 Teknik Modelleme ve Çözümler

Sistem Performansı:
Yüksek veri hacminin Excel üzerinde performans kaybına yol açmaması için tablolar doğrudan sayfalara yüklenmemiş, Power Query aracılığıyla Yalnızca Bağlantı Oluştur (Connection Only) yöntemiyle doğrudan veri modeline aktarılmıştır.

Veri İlişkileri:
Boyut ve olgu tabloları arasında tek yönlü filtre akışına sahip Yıldız Şeması (Star Schema) yapısı kurulmuştur.

Veri Kaybının Önlenmesi:
İlk birleştirme aşamasında oluşan veri kaybı hatası, Power Query üzerindeki birleştirme türünün varsayılan İç Birleşim (Inner Join) yerine Sol Dış Birleşim (Left Outer Join) olarak güncellenmesiyle giderilmiş ve 112.650 satırın tamamı korunmuştur.

DAX Çözümü:
Ürün kategorileri bazında filtre akışının kilitlenmesini engellemek ve her kategorinin kendi memnuniyet puanını dinamik olarak hesaplayabilmek için yazılan DAX ölçüsü:

Kategori_Memnuniyeti = CALCULATE(AVERAGE(olist_order_reviews_dataset[review_score]); TREATAS(VALUES(olist_order_items_dataset[order_id]); olist_orders_dataset[order_id]))

Analiz Bulguları
Kategori Performansı:
- Sağlık ve Güzellik (beleza_saude): 125,86 Milyon TL ciro ve 9.670 adet satışla ciro lideridir[cite: 1].
- Saat ve Hediye (relogios_presentes): 120,50 Milyon TL ciro ve 5.991 adet satışla birim başına getirisi en yüksek kategoridir.
- Ev Tekstili (cama_mesa_banho): 103,69 Milyon TL ciro ve 11.115 adet satışla en yüksek sipariş adetine sahip alandır[cite: 1].

Bölgesel Durum:
- Sao Paulo (SP): Toplam cironun 520,29 Milyon TL'sini oluşturmaktadır[cite: 1]. Lojistik merkeze yakınlığı sebebiyle kargo maliyeti düşüktür ve memnuniyet puanı 4.19 ile en yüksek eyalettir.
- Rio de Janeiro (RJ): 182,40 Milyon TL ciro ile ikinci büyük pazar olmasına rağmen, kargo gecikmeleri ve yüksek lojistik maliyetleri sebebiyle memnuniyet puanı 3.89 seviyesine gerilemiştir.

Stratejik Öneriler

- Dağıtım Merkezleri: Rio de Janeiro ve Minas Gerais gibi yüksek cirolu ancak lojistik gecikme yaşanan bölgelerde mikro dağıtım merkezleri kurularak teslimat süreleri kısaltılmalıdır.
- Lojistik Ortaklıklar: Rio de Janeiro bölgesindeki kargo süreçleri denetlenmeli, teslimat sürelerini kısaltmak amacıyla yerel kurye ağlarıyla alternatif anlaşmalar yapılmalıdır.
- Pazarlama Stratejisi: Lojistik yükü az, birim kârlılığı yüksek olan Saat ve Hediye kategorisindeki satışları artıracak kampanyalara öncelik verilmelidir.
