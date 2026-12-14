# Siemens PLC ve HMI ile Sıralı İki Motor Kontrolü

## Proje Hakkında

Bu projede Siemens S7-1200 PLC ve SIMATIC HMI kullanılarak iki asenkron motorun zamanlayıcı tabanlı sıralı kontrolü gerçekleştirilmiştir. PLC programı Ladder Diagram (LAD) diliyle hazırlanmış, motorların çalışma ve durma durumları HMI simülasyonu üzerinden izlenmiştir.

## Kullanılan Donanım ve Yazılımlar

- Siemens TIA Portal V18
- Siemens S7-1200 CPU 1214C DC/DC/DC
- SIMATIC KTP700 Basic PN HMI
- Ladder Diagram (LAD)
- TON zamanlayıcıları
- HMI Runtime Simulator

## Sistemin Çalışma Senaryosu

1. START butonuna basıldığında Motor 1 çalışmaya başlar.
2. İlk 10 saniye boyunca yalnızca Motor 1 çalışır.
3. 10 saniye sonunda Motor 2 devreye girer.
4. Her iki motor 15 saniye boyunca birlikte çalışır.
5. Toplam 25 saniye sonunda iki motor otomatik olarak durur.
6. STOP butonu ile çalışma herhangi bir aşamada durdurulabilir.

| Zaman | Motor 1 | Motor 2 |
|---|---|---|
| Başlangıç | Duruyor | Duruyor |
| 0–10 saniye | Çalışıyor | Duruyor |
| 10–25 saniye | Çalışıyor | Çalışıyor |
| 25. saniye sonrası | Duruyor | Duruyor |

## PLC Program Yapısı

| Network | Görevi |
|---|---|
| Network 1 | Sistemin genel başlatma ve mühürleme kontrolü |
| Network 2 | Motor 1'in tek başına çalışma süresinin belirlenmesi (TON, 10 s) |
| Network 3 | Motor 1 ve Motor 2'nin sıralı çalışma kontrolü |
| Network 4 | Motorların birlikte çalışma süresinin belirlenmesi (TON, 15 s) |

## PLC Adresleri

| Adres | Açıklama |
|---|---|
| %M5.0 | HMI START butonu |
| %M5.1 | HMI STOP butonu |
| %M5.2 | Sistem başlatma biti |
| %Q0.0 | Motor 1 çıkışı |
| %Q0.1 | Motor 2 çıkışı |
| %DB1 | Zamanlayıcı 1 |
| %DB2 | Zamanlayıcı 2 |

## HMI Tasarımı

HMI ekranında START ve STOP butonları, iki asenkron motor grafiği ve motor çıkışlarının durumunu gösteren renkli göstergeler bulunmaktadır.

- Yeşil gösterge: Motor çalışma komutu aktif.
- Turuncu gösterge: Motor çalışma komutu pasif.

## Simülasyon Görselleri

### 1. Sistemin Başlangıç Durumu

![Sistemin başlangıç durumu](01_Sistemin_Baslangic_Durumu.png)

### 2. Motor 1'in Tek Başına Çalışması

![Motor 1 çalışıyor](02_Motor_1_Tek_Basina_Calisiyor.png)

### 3. İki Motorun Birlikte Çalışması

![İki motor birlikte çalışıyor](03_Motor_1_ve_Motor_2_Birlikte_Calisiyor.png)

### 4. Süre Sonunda Motorların Durması

![Motorların durması](04_Sure_Sonunda_Motorlarin_Durmasi.png)

## Proje Dosyası

[TIA Portal V18 proje arşivi (.zap18)](MOTOR%20KONTROL%20UYGULAMASI-HMI.zap18)

Proje arşivi TIA Portal V18 üzerinden geri yüklenerek incelenebilir.

## Projenin Amacı

PLC programlama, mühürleme devreleri, TON zamanlayıcıları, sıralı motor kontrolü ve PLC-HMI entegrasyonu konularında uygulamalı deneyim kazanmak.

**Not:** Bu çalışma bir simülasyon uygulamasıdır. HMI göstergeleri PLC çıkış durumlarını temsil eder; fiziksel motor geri bildirimi veya saha güvenlik sistemlerinin doğrulandığı anlamına gelmez.

## Geliştirici

**Mustafa Şahin**

Elektrik-Elektronik Mühendisi

[GitHub Profili](https://github.com/msahin-engineering)
