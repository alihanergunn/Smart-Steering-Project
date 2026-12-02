
# **Akıllı Direksiyon Simidi: İleri Sürüş Destek Sistemleri için**

Yıldız Teknik Üniversitesi, Elektrik-Elektronik Fakültesi **Çok Disiplinli Tasarım Projesi** kapsamında geliştirilip proje fuarında sergilenmiştir (Sonuç Raporu: 22.01.2025).

<img width="677" height="461" alt="image" src="https://github.com/user-attachments/assets/b58ff951-91d9-4d08-90e3-fb76b1d52fb6" />

## **Özet**

Bu proje, sürüş güvenliğini artırmak amacıyla tasarlanmış akıllı bir direksiyon simidi sistemidir. Direksiyon üzerine yerleştirilen sensörler sayesinde sürücünün direksiyonu **kavrama açısı ve konumu** ile **nabız** ve **vücut sıcaklığı** verileri gerçek zamanlı olarak okunur. Yanlış tutuş pozisyonu, tek elle kullanım veya normal aralığın dışında sağlık verisi tespit edildiğinde sistem sürücüye **görsel ve işitsel geri bildirim** verir.

Sistem, mevcut araçlardaki ileri sürüş destek sistemlerine (ADAS) entegre edilebilecek şekilde, uygun maliyetli, kolay temin edilebilir ve seri üretime elverişli bileşenlerle tasarlanmıştır.

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/b0fa8861-6b34-4078-8c2d-6f0f5f7e51bb" />

## **Projenin Amacı**

- Sürücü ile araç arasındaki etkileşime katkı sağlayan akıllı bir direksiyon simidi geliştirmek
- Tutuş açısını ve konumunu ölçerek hatalı veya tek elle kullanımı tespit etmek
- Temas yoluyla nabız ve sıcaklık ölçerek sürücünün sağlık durumunu takip etmek
- Anormal durumlarda sürücüyü anında uyararak trafik kazalarının önlenmesine katkıda bulunmak

## **Sistem Mimarisi**

```
Sensörler ──► Arduino Mega 2560 ──USB──► Bilgisayar
(dokunma, nabız,                          ├─ FastAPI (backend)
 sıcaklık)                                ├─ PostgreSQL (veri tabanı)
                                          └─ PyQt5 (arayüz + uyarılar)
```

## **Donanım**

| Bileşen | Görevi |
|---|---|
| **Arduino Mega 2560 R3 (CH340)** | Sensör verilerini toplayan ve işleyen mikrodenetleyici (ATmega2560, 5V, 54 dijital I/O) |
| **TTP223 kapasitif dokunma sensörleri** | Direksiyon çevresine yerleştirilmiş, hangi bölgelerin tutulduğunu algılar |
| **MLX90614ESF-BCC** | Temassız kızılötesi sıcaklık sensörü (ateş/sıcaklık ölçümü) |
| **MAX30100** | Kırmızı ve kızılötesi LED ile çalışan nabız ve oksimetre sensörü |
| **Direksiyon simidi** | Sensörlerin monte edildiği hazır, internetten temin edilen direksiyon |
| **Jumper ve USB kablolar** | Sensör-Arduino bağlantısı ve bilgisayarla seri haberleşme |

## **Yazılım**

- **PostgreSQL:** Sensör verilerinin saklandığı ilişkisel veri tabanı. Üç tablo bulunur:
  - `heart_beat_sensor` (id, timestamp, bpm)
  - `temp_sensor` (id, timestamp, temperature)
  - `touch_sensor` (id, timestamp, touch: JSONB)
- **FastAPI:** Sensör verilerini doğrulayıp işleyen ve veri tabanına aktaran backend servisi. Otomatik veri doğrulama ve API dokümantasyonu sağlar.
- **PyQt5:** Masaüstü kullanıcı arayüzü ("Akıllı Sürüş Sistemi"). Direksiyon üzerindeki tutulan bölgeleri, kalp atışını, sıcaklığı ve tutuş açısını anlık olarak gösterir ve uyarı verir.

## **Yapılanlar**

1. Akıllı direksiyon sistemleri üzerine literatür incelemesi yapıldı.
2. Hazır bir direksiyon simidi üzerine dokunma, nabız ve sıcaklık sensörleri yerleştirildi.
3. Sensörler Arduino Mega 2560'a bağlanarak veri toplama yazılımı hazırlandı.
4. PostgreSQL veri tabanı ve FastAPI backend servisi oluşturuldu.
5. PyQt5 ile gerçek zamanlı görselleştirme ve görsel/işitsel uyarı arayüzü geliştirildi.
6. Sistem entegre edilerek farklı tutuş pozisyonları ve fiziksel değerlerle test ve kalibrasyon yapıldı.

## **Görevlerim**

1. Proje başlangıç aşamasında projenin kapsamını belirledim: hangi sensörlerin kullanılacağına ve hangi verilerin (tutuş konumu, nabız, sıcaklık) ölçüleceğine karar verdim.
2. Diğer ekiplerin Arduino kartını ve sensör modellerini belirlemesinin ardından, ilgili gerilim sınırlarını aşmayacak şekilde batarya seçimini yaptım (Arduino Mega 2560 için önerilen giriş gerilimi 7-12V).
3. Sensörler ile Arduino arasındaki bağlantıları jumper kablolarla sağladım.
4. Yazılım ekibi çalışmalarını tamamladıktan sonra tüm ekipmanların direksiyon üzerine montajını ve düzenlemesini yaptım.
5. Projenin sonuç raporunu hazırladım.

## **Sonuçlar**
Direksiyon 12 bölgeye ayrılmış olup arayüzde tutulan bölgeler yeşil ile gösterilir.
Arayüzde anlık kalp atışı (BPM), sıcaklık ve tutuş açısı bilgileri görüntülenir.
Sistem, sürücünün dikkatini dağıtmayacak şekilde tasarlanmıştır.
Kullanılan bileşenler uygun maliyetli, kolay bulunabilir ve geri dönüşüme uygundur; bu nedenle tasarım seri üretime elverişlidir.
Sürücü sağlık verilerinin gizliliği ve etik kullanımı tasarım ilkeleri arasındadır.
Kullanılan Teknolojiler

Arduino · C/C++ · Python · FastAPI · PostgreSQL · PyQt5

# **Notlar**

Proje kapsamında başlangıçta GSR (galvanik deri tepkisi) sensörü de planlanmış, ancak nihai prototipte dokunma, nabız ve sıcaklık sensörleri kullanılmıştır.

## Proje raporu

- [Akıllı Direksiyon Geliştirme Projesi — YTÜ Proje Fuarı (PDF)](report/Akilli-Direksiyon-Gelistirme-Projesi-YTU-Proje-Fuari.pdf)

Teknik yöntem, tasarım ayrıntıları ve proje kapsamı için rapora bakınız.
