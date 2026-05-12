# Büyük Veri ML Pipeline: Uçtan Uca Taksi Ücreti Tahminlemesi

Bu proje, New York TLC taksi yolculuk verilerini kullanarak uçtan uca bir büyük veri işleme ve makine öğrenmesi boru hattı (pipeline) kurmayı amaçlamaktadır. Proje, Docker konteynerleri üzerinde çalışarak gerçek zamanlı veri akışı, veri işleme, Delta Lake depolama ve model eğitimini kapsamaktadır.

## Proje Mimarisi

Sistem birbirine entegre 6 ana katmandan oluşmaktadır:
1. **Konteynerizasyon:** Docker ve Docker Compose (İzole ağ yapısı)
2. **Veri Üretimi (Streaming):** Apache Kafka & Python Producer
3. **Veri İşleme:** Apache Spark (Structured Streaming ve Batch Processing)
4. **Depolama:** Delta Lake (Bronze, Silver ve Gold mimarisi)
5. **Makine Öğrenmesi:** Spark MLlib & MLflow (5 Farklı Algoritma & 3-Katlı Cross Validation)
6. **Görselleştirme:** Matplotlib & Seaborn (Mega Dashboard)

## Kurulum ve Çalıştırma
1. Repoyu Klonlayın ve Doğru Branch'e Geçin
2. Docker Konteynerlerini Ayağa Kaldırın: docker-compose up -d --build
3. Konteynerlar ayağa kalktıktan sonra, arka planda çalışan Python kodumuzun (Producer) çıktılarını görmek için şu komutu terminale yaz: docker logs -f taxi_producer
4. Akan Veriyi işlemek için Jupyter Lab (Spark) ortamına bağlanmamız gerekiyor. Jupyter Lab güvenlik amacıyla bir "token" (şifre) ile başlar. Bu token'ı öğrenmek için terminaline şu komutu yaz: docker logs spark_workspace
5. Çıkan logların sonlarına doğru [http://127.0.0.1:8888/lab?token=](http://127.0.0.1:8888/lab?token=)... şeklinde bir bağlantı göreceksin. Bu bağlantıyı kopyala ve tarayıcına yapıştırarak Jupyter arayüzüne gir. Sol taraftaki dosya gezgininde work isimli klasöre çift tıkla. Burada sağ tıklayıp yeni bir Python 3 Notebook oluştur. Proje yönergesinde "Her adım için ayrı notebook (adım numarası ile isimlendirilmiş)" kuralı olduğu için, bu dosyanın adını 03_Spark_Streaming_ve_Delta.ipynb olarak değiştir.
6. Jupyter Lab'dan devam et...

NOT: Dockerı ayağa kaldırdıktan sonra çıktıları göremezseniz(NoBrokersAvailable hatası alırsanız) bu hata kafka daha hazır hale gelmeden kafkaproducera bağlanılmaya çalışıldığı için gerçekleşir. Çözüm için ben producer kısmına 30 sn bekleme kodu ekledim fakat eğer tekrar hata alıyorsanız sizin pc'nizde biraz daha uzun beklemeye ihtiyaç olabilir bunu kontrol etmek için docker desktop'un arayüzünü veya terminal üzerinden "docker ps -a" komutu ile tüm container’ların (fail olmuş / exited olanlar dahil) durumunu görebilirsiniz.