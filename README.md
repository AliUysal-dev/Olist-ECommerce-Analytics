Olist Brezilya E-Ticaret Veri Analizi ve Raporu

Bu çalışma, Brezilya pazarının lojistik ve satış verilerini içeren Olist veri setinin veri modelleme ve iş analitiği süreçlerini kapsamaktadır. Proje kapsamında 112.650 sipariş kalemi temizlenmiş, ilişkilendirilmiş ve raporlanmıştır.

Genel Performans Göstergeleri

- Toplam Ciro: 13.591.643,70 TL
- Toplam Sipariş Kalemi: 112.650 Adet
- Toplam Lojistik Gideri: 2.251.909,54 TL
- Ortalama Müşteri Memnuniyeti: 4.10 / 5.0

Teknik Modelleme ve Çözümler

Sistem Performansı:
Yüksek veri hacminin Excel üzerinde performans kaybına yol açmaması için tablolar doğrudan sayfalara yüklenmemiş, Power Query aracılığıyla Yalnızca Bağlantı Oluştur (Connection Only) yöntemiyle doğrudan veri modeline aktarılmıştır.

Veri İlişkileri:
Boyut ve olgu tabloları arasında tek yönlü filtre akışına sahip Yıldız Şeması (Star Schema) yapısı kurulmuştur.

Veri Kaybının Önlenmesi:
İlk birleştirme aşamasında oluşan veri kaybı hatası, Power Query üzerindeki birleştirme türünün varsayılan İç Birleşim (Inner Join) yerine Sol Dış Birleşim (Left Outer Join) olarak güncellenmesiyle giderilmiş ve 112.650 satırın tamamı korunmuştur.

Veri Tipi Doğrulama (Ondalık Ayracı Düzeltmesi):
İlk analizde toplam ciro rakamının gerçek değerin yaklaşık 90-100 katı çıktığı tespit edilmiştir. Kök neden araştırıldığında, price ve freight_value sütunlarının Power Query tarafından yanlış yerel ayar (locale) ile sayısal tipe dönüştürüldüğü, bu nedenle ondalık ayracının kaybolup değerlerin tam sayıya yuvarlandığı belirlenmiştir. Sütunlar İngilizce (ABD) yerel ayarı kullanılarak ondalıklı sayı tipine yeniden dönüştürülmüş ve rakamlar gerçek değerlerine kavuşturulmuştur.

Ürün Tekilliği Kontrolü:
olist_products_dataset tablosunda kategori çeviri birleştirmesi sırasında oluşan yinelenen product_id kayıtları tespit edilmiş ve kaldırılmıştır; bu adım, satış adedi ve ciro toplamlarının gerçek değerlerini yansıtmasını sağlamıştır.

DAX Çözümü:
Ürün kategorileri bazında filtre akışının kilitlenmesini engellemek ve her kategorinin kendi memnuniyet puanını dinamik olarak (siparişleri tekrar saymadan) hesaplayabilmek için yazılan DAX ölçüsü:

Kategori_Memnuniyeti = CALCULATE(AVERAGE(olist_order_reviews_dataset[review_score]); TREATAS(VALUES(olist_order_items_dataset[order_id]); olist_orders_dataset[order_id]))

Analiz Bulguları

Kategori Performansı:
- Sağlık ve Güzellik (beleza_saude): 1.258.681 TL ciro ve 9.670 adet satışla ciro lideridir.
- Saat ve Hediye (relogios_presentes): 1.205.006 TL ciro ve 5.991 adet satışla ikinci en yüksek ciroya sahiptir.
- Ev Tekstili (cama_mesa_banho): 1.036.989 TL ciro ve 11.115 adet satışla en yüksek sipariş adetine sahip alandır.

Bölgesel Durum:
- Sao Paulo (SP): Toplam cironun 5.202.955 TL'sini oluşturmaktadır ve platformun en büyük tekil pazarıdır. Yüksek sipariş hacmine rağmen memnuniyet puanı 4.20 ile ülke ortalamasının belirgin şekilde üzerindedir.
- Rio de Janeiro (RJ): 1.824.093 TL ciro ile ikinci büyük pazar olmasına rağmen, kargo gecikmeleri ve yüksek lojistik maliyetleri sebebiyle memnuniyet puanı 3.89 seviyesine gerilemiştir.

Stratejik Öneriler

- Dağıtım Merkezleri: Rio de Janeiro ve Minas Gerais gibi yüksek cirolu ancak lojistik gecikme yaşanan bölgelerde mikro dağıtım merkezleri kurularak teslimat süreleri kısaltılmalıdır.
- Lojistik Ortaklıklar: Rio de Janeiro bölgesindeki kargo süreçleri denetlenmeli, teslimat sürelerini kısaltmak amacıyla yerel kurye ağlarıyla alternatif anlaşmalar yapılmalıdır.
- Pazarlama Stratejisi: Yüksek ciro ve yüksek memnuniyet puanına sahip Sağlık ve Güzellik ile Saat ve Hediye kategorilerindeki satışları artıracak kampanyalara öncelik verilmelidir.
