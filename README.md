# 🤖 Yerel RAG Bilgi Asistanı (Local RAG Knowledge Assistant)

Bu proje, tamamen yerel ortamda (offline/gizlilik odaklı) çalışan, kendi belgeleriniz (`.pdf` ve `.txt`) üzerinden bilgi çıkarımı yapabilen ve sorularınızı bu belgelere dayalı olarak yanıtlayan bir **RAG (Retrieval-Augmented Generation)** tabanlı bilgi asistanıdır.

---

## 🌟 Özellikler

* **Tamamen Yerel ve Gizli:** Verileriniz dış sunuculara gönderilmez; tüm vektörleştirme ve dil modeli işlemleri yerel makinenizde gerçekleşir.
* **Çoklu Format Desteği:** `data/` dizini altındaki hem `.txt` (metin) hem de `.pdf` dosyalarını otomatik olarak okur ve işler.
* **Modüler Mimari:** Konfigürasyon, veri işleme (ingestion), vektör veritabanı ve RAG motoru birbirinden bağımsız, temiz modüller halinde tasarlanmıştır.
* **Kaynak Odaklı Yanıtlar:** Sorularınıza, yalnızca yüklediğiniz dokümanlardaki bağlama dayanarak doğru ve tutarlı yanıtlar üretir.

---

## 📂 Proje Dizin Yapısı

```text
Yerel-RAG-Bilgi-Asistan--main/
│
├── app.py                  # Uygulamanın ana giriş noktası ve kullanıcı arayüzü/akışı
├── requirements.txt        # Proje için gerekli Python kütüphaneleri
│
├── data/                   # Bilgi tabanını oluşturan kaynak belgeler
│   ├── Bilgisayar.txt
│   ├── MicrosoftStaj.pdf
│   ├── Notlar.txt
│   ├── Sinav.pdf
│   └── Steganografi.txt
│
└── src/                    # Çekirdek uygulama modülleri
    ├── __init__.py
    ├── config.py           # Model adları, dosya yolları ve genel ayarlar
    ├── ingestion.py        # Belgelerin okunması ve parçalara (chunk) ayrılması
    ├── database.py         # Vektör veritabanı yönetimi ve indeksleme
    └── rag_engine.py       # Sorgu işleme, bağlam getirme ve yanıt üretme motoru
```

---

## 🛠️ Kurulum

Projeyi yerel bilgisayarınızda çalıştırmak için aşağıdaki adımları takip edin:

### 1. Depoyu Klonlayın veya İndirin
```bash
git clone https://github.com/kullanici-adiniz/Yerel-RAG-Bilgi-Asistan-.git
cd Yerel-RAG-Bilgi-Asistan--main
```

### 2. Sanal Ortam (Virtual Environment) Oluşturun
Bağımlılık çakışmalarını önlemek için bir sanal ortam oluşturmanız önerilir:
```bash
python -m venv venv

# Windows için aktif etme:
venv\Scripts\activate

# macOS / Linux için aktif etme:
source venv/bin/activate
```

### 3. Gerekli Kütüphaneleri Yükleyin
```bash
pip install -r requirements.txt
```

*(Not: Yerel LLM çalıştırmak için sisteminizde Ollama veya ilgili yerel model altyapısının kurulu ve çalışır durumda olduğundan emin olun. Detaylı ayarları `src/config.py` dosyasından kontrol edebilirsiniz.)*

---

## 🚀 Kullanım

1. **Belgelerinizi Ekleyin:** Sorgulamak istediğiniz `.pdf` veya `.txt` uzantılı dosyaları `data/` klasörünün içine yerleştirin.
2. **Ayarları Yapılandırın (İsteğe Bağlı):** `src/config.py` dosyası üzerinden kullanılacak embedding modelini, LLM modelini veya metin parçalama (chunk size) boyutlarını özelleştirebilirsiniz.
3. **Uygulamayı Başlatın:**
   ```bash
   python app.py
   ```
   *(Not: Eğer arayüz olarak Streamlit kullanıldıysa `streamlit run app.py` komutu ile başlatın.)*

---

## 🧩 Modül Açıklamaları

* **`src/config.py`:** Proje genelindeki sabitleri, dosya dizinlerini ve model parametrelerini barındırır.
* **`src/ingestion.py`:** `data/` klasöründeki belgeleri tarar, metin içeriklerini çıkarır ve arama performansını artırmak için anlamlı parçalara (chunks) böler.
* **`src/database.py`:** Metin parçalarını vektörlere (embeddings) dönüştürerek yerel vektör veritabanına kaydeder ve benzerlik aramalarını yönetir.
* **`src/rag_engine.py`:** Kullanıcıdan gelen soruyu alır, veritabanından en alakalı belge parçalarını getirir ve yerel dil modeline bağlam olarak sunarak nihai yanıtı oluşturur.

---

## 🤝 Katkıda Bulunma

Katkılarınız projeyi daha iyi hale getirmemize yardımcı olur! Hata bildirimleri veya yeni özellik önerileri için bir *Issue* açabilir ya da doğrudan *Pull Request* gönderebilirsiniz.
