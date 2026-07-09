# B2B Karbon Ayak İzi Analitiği ve ESG Raporlama Paneli

## İş Hedefi (Business Objective)
Bu proje, B2B şirketlerin karbon emisyonu takibi için uçtan uca bir veri boru hattı ve interaktif bir yönetim paneli sunar. Çevresel, Sosyal ve Kurumsal Yönetişim (ESG) verilerinin manuel işlenme darboğazını çözer ve raporlama iş akışını otomatikleştirir. Sistem, şirketlerin raporlama gecikmelerini azaltmak ve sürdürülebilirlik uyumluluğu için veriye dayalı aksiyon almasını sağlamak amacıyla tasarlanmıştır.





## Mimari ve Kullanılan Teknolojiler
*   **Arayüz (UI):** React, TypeScript, Tailwind CSS, shadcn/ui
*   **Veri İşleme ve Modelleme:** Python (Pandas), SQL, [dbt / DuckDB]
*   **Görselleştirme:** [Plotly / Power BI / Özel React Grafikleri]
*   **Yapay Zeka Entegrasyonu:** [Azure AI Foundry / Yerel LLM - Eğer yapılandırılmamış verileri ayrıştırmak için kullanıldıysa]

## Temel Özellikler ve Sağlanan İçgörüler

### 1. Merkezi Gösterge Paneli (Dashboard)

<img width="904" height="580" alt="1" src="https://github.com/user-attachments/assets/9b43db41-842d-459d-8722-17baf1e3fbe7" />

*   **Ne İşe Yarar:** Toplam karbon ayak izi metriklerini ve aydan aya değişim trendlerini tek bir ekranda toplar.
*   **İş Değeri:** Yöneticilerin Kapsam 1, 2 ve 3 emisyonlarını yıllık hedeflere kıyasla anlık olarak izlemesine olanak tanır.

### 2. Otomatik Emisyon Veri Girişi

<img width="925" height="414" alt="2" src="https://github.com/user-attachments/assets/be137acb-9a16-4353-bc36-91ee039bf7cc" />

*   **Ne İşe Yarar:** Kurumsal departmanlardan gelen ham emisyon verilerinin girişini ve doğrulanmasını standart hale getirir.
*   **İş Değeri:** Manuel veri girişi hatalarını ortadan kaldırır ve veri toplama sürecindeki operasyonel yükü sıfırlar.

### 3. Uyumluluk Odaklı Raporlama

<img width="915" height="421" alt="3" src="https://github.com/user-attachments/assets/231dbf1a-707f-4add-9abd-863581d342d9" />

*   **Ne İşe Yarar:** Sektör ve kaynağa göre karbon çıktısını detaylandıran otomatik, yapılandırılmış raporlar üretir.
*   **İş Değeri:** Zorunlu ESG uyumluluk raporlarını hazırlamak için harcanan adam-saat maliyetini ciddi oranda düşürerek süreç verimliliği sağlar.

## Kurulum ve Çalıştırma

### Arayüz (Frontend) Kurulumu
1. Depoyu klonlayın: `git clone [Repo-Adresi]`
2. Proje dizinine gidin: `cd b2b-carbon-footprint-app`
3. Bağımlılıkları yükleyin: `npm install`
4. Geliştirme sunucusunu başlatın: `npm run dev`

### Veri Boru Hattı (Data Pipeline) Çalıştırma
*(Veri dönüşümlerini çalıştıran ayrı bir Python/dbt betiğiniz varsa)*
1. `pip install -r requirements.txt`
2. `python run_pipeline.py`
