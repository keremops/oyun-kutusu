# 🎮 Oyun Kutusu (GameBox)

![Project Status](https://img.shields.io/badge/status-active-success.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Version](https://img.shields.io/badge/version-1.0.0-purple.svg)

**Oyun Kutusu**, 10-15 yaş grubu öğrencilerin sözel ve sayısal zekâ becerilerini geliştirmek amacıyla tasarlanmış, tek bir arayüz üzerinden erişilebilen web tabanlı bir hibrit oyun platformudur.

[Canlı Demo İçin Tıklayın](https://akerem16.github.io/oyun-kutusu/)

---

## 📑 İçindekiler
- [Proje Hakkında](#-proje-hakkında)
- [Özellikler](#-özellikler)
- [Oyun Modülleri](#-oyun-modülleri)
- [Teknolojiler](#-teknolojiler)
- [Kurulum ve Kullanım](#-kurulum-ve-kullanım)
- [Yapılandırma](#-yapılandırma)
- [Gelecek Planları](#-gelecek-planları)

---

## 🚀 Proje Hakkında

Bu proje, sınıf içi etkinliklerde akıllı tahta veya tabletler üzerinden oynanmak üzere geliştirilmiştir. Kurulum gerektirmeyen yapısı (Single File HTML) sayesinde internet bağlantısı olan her cihazda anında çalışır. Proje, modern web standartlarına uygun olarak, kullanıcı deneyimi (UX) ön planda tutularak tasarlanmıştır.

## ✨ Özellikler

* **Tek Dosya Mimarisi:** HTML, CSS ve JS tek bir dosyada birleştirilmiştir, taşıması ve paylaşması kolaydır.
* **Duyarlı Tasarım (Responsive):** Mobil, tablet ve masaüstü (akıllı tahta) uyumluluğu.
* **Tema Desteği:** Göz yormayan **Koyu Mod (Dark Mode)** varsayılan olarak gelir, isteğe bağlı Aydınlık Mod'a geçilebilir.
* **Yönetim Paneli:** Her oyun için süre, hak ve zorluk seviyesi ayarlanabilir.
* **Canlı Skor Tablosu:** Oturum bazlı anlık liderlik sıralaması.

---

## 🎲 Oyun Modülleri

### 1. 📚 Kelime Arenası
TDK (Türk Dil Kurumu) veritabanı ile entegre çalışan bu modül, öğrencilerin kelime dağarcığını geliştirir.
* **Mekanizma:** Verilen son harf ile yeni kelime türetme.
* **API Entegrasyonu:** Girilen kelimenin geçerliliği anlık olarak TDK API üzerinden sorgulanır.
* **Özellikler:** Kelime anlamını gösterme, "Ğ" harfi kuralı yönetimi, pas hakkı sistemi.

### 2. 🕵️‍♂️ Kod Kırıcı
Klasik "Mastermind" oyununun sayısal versiyonudur. Mantıksal çıkarım yeteneğini ölçer.
* **Mekanizma:** Bilgisayarın tuttuğu gizli sayıyı ipuçlarına göre bulma.
* **Geri Bildirim:**
    * 🟢 **Yeşil:** Rakam ve yeri doğru.
    * 🟡 **Sarı:** Rakam var ama yeri yanlış.
    * ⚪ **Gri:** Rakam gizli sayıda yok.
* **Algoritma:** Mükerrer sayıları (duplicate) doğru analiz eden gelişmiş kontrol algoritması.

---

## 🛠 Teknolojiler

Proje, harici kütüphane bağımlılığı olmadan "Vanilla" teknolojilerle geliştirilmiştir.

| Teknoloji | Kullanım Alanı |
| :--- | :--- |
| **HTML5** | Semantik yapı ve iskelet |
| **CSS3** | Flexbox/Grid yapısı, Animasyonlar (`keyframes`), CSS Variables (Tema) |
| **JavaScript (ES6+)** | Oyun motoru, DOM manipülasyonu, Async/Await (Fetch API) |
| **TDK API** | Türkçe sözlük veri kaynağı |

---

## 📥 Kurulum ve Kullanım

Bu proje herhangi bir derleme (build) işlemi veya sunucu kurulumu gerektirmez.

**Yerel Kullanım:**
1.  Repo'yu klonlayın veya ZIP olarak indirin.
2.  `index.html` dosyasını tarayıcınızda (Chrome, Edge, Firefox vb.) açın.

**Sunucu Kullanımı:**
Dosyayı herhangi bir statik dosya sunucusuna (GitHub Pages, Vercel, Netlify) yüklemeniz yeterlidir.

---

## ⚙️ Yapılandırma

Oyun başlangıcında aşağıdaki parametreler özelleştirilebilir:

* **Oyuncu Sayısı:** 2 ile 50 arasında katılımcı eklenebilir.
* **Süre:** Her tur için düşünme süresi (Saniye cinsinden).
* **Pas Hakkı:** Oyuncuların zorlandığında sırayı atlama hakkı.
* **Yasaklı Harfler (Kelime Oyunu):** Zorluk seviyesini artırmak için belirli harfleri engelleme.
* **Basamak Sayısı (Sayı Oyunu):** 3 ile 8 basamak arasında gizli sayı uzunluğu.

---

## 🗺 Gelecek Planları (Roadmap)

- [ ] **v2.0:** Firebase entegrasyonu ile kalıcı skor tablosu.
- [ ] **v2.1:** WebSocket ile çok oyunculu (Multiplayer) online mod.
- [ ] **v2.2:** Öğretmen yönetim paneli (Admin Dashboard).

---

## 📄 Lisans

Bu proje eğitim amaçlı geliştirilmiş olup MIT Lisansı ile açık kaynak olarak sunulmaktadır.