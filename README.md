# Aster İş Emri

Sipariş takip programının iş emri bölümü: iş emrinin açılmasından kapatılmasına kadar olan adımlar ve sayfaya bölüm düğmeleri ekleyen kodlar.

**İçindekiler**

- [Genel akış](#genel-akış)
- [İş emri durumları](#iş-emri-durumları)
- [İş emri sayfası](#iş-emri-sayfası)
- [Stok nasıl değişir](#stok-nasıl-değişir)
- [Örnek](#örnek)
- [Bölümler](#bölümler)
- [Kodlar](#kodlar)
- [Kontrol listesi](#kontrol-listesi)

## Genel akış

```mermaid
flowchart LR
    A[Satış Siparişi] --> B[İş Emri Oluştur]
    B --> C[Plan Onayı]
    C --> D[Üretim Takip]
    D --> E[Kalite Onayı]
    E --> F[İş Emri Kapatma]
    F --> G[Stok]
```

İş emri bekleyen bir satış siparişinden ya da siparişsiz, elle açılabilir.

| Adım | Sayfa | Ne yapılır |
|---|---|---|
| 1 | İş Emri Oluştur | Ürün, miktar ve termin tarihi girilip kaydedilir |
| 2 | İş Emri Oluştur | Plan onayı verilir, reçetedeki malzemeler ayrılır |
| 3 | Üretim Takip | Gerçekleşen miktar ve varsa fire girilir, üretim onayı verilir |
| 4 | Kalite Onayı | Kabul edilen miktar girilir, kalite onayı verilir |
| 5 | İş Emri Kapatma | İş emri kapatılır, ürün stoğa geçer |

## İş emri durumları

| Durum | Anlamı |
|---|---|
| Taslak | Kaydedildi, plan onayı bekliyor |
| Planlama Onayladı | Malzemeler ayrıldı, üretim bekliyor |
| Üretim Onaylandı | Üretim bitti, kalite bekliyor |
| Kalite Onaylandı | Kalite bitti, kapatma bekliyor |
| Kapatıldı | Ürün stoğa geçti |
| İptal | İş emri iptal edildi, ayrılan malzemeler serbest kaldı |

## İş emri sayfası

**Alanlar**

| Alan | Açıklama |
|---|---|
| İş Emri No | Kayıtta otomatik verilir, elle yazılmaz |
| Ürün Kodu | Ürün ağacı olan ürünlerden seçilir |
| Ürün Adı | Ürün koduna göre kendiliğinden gelir |
| Planlanan Miktar | Sıfırdan büyük olmalıdır |
| Termin Tarihi | İsteğe bağlı |
| Açıklama | İsteğe bağlı |

**Düğmeler**

| Düğme | Görevi |
|---|---|
| İş Emri'ne Çevir | Seçili satış siparişini alanlara aktarır |
| Kaydet | Yeni iş emrini taslak olarak kaydeder |
| Güncelle | Seçili iş emrini değiştirir, onaylıysa ayrılan malzemeyi yeniden hesaplar |
| Plan Onayı | Malzemeleri ayırır; stok yetmezse onay verilmez |
| İptal Et | Üretim onayından önce iş emrini iptal eder |
| Temizle | Alanları boşaltır, kayıtlı iş emrine dokunmaz |
| Satın Alma Talebi | Eksik malzemeler için talep açar |
| İş Emri Çıktısı | İş emrini yazdırır |

## Stok nasıl değişir

| Adım | Malzeme | Ürün |
|---|---|---|
| Plan Onayı | Ayrılır (rezerve) | Değişmez |
| Üretim Onayı | Stoktan düşer | Karantinaya girer |
| Kalite Onayı | Değişmez | Kabul edilen miktar kapatmayı bekler |
| İş Emri Kapatma | Değişmez | Kullanılabilir stoğa geçer |

## Örnek

A mamulü: 1 B + 1 C + 1 D. B yarı mamulü: 1 C + 1 D.

B stokta yoksa önce B için, sonra A için iş emri açılır:

| | Başta | B bitince | A bitince |
|---|---|---|---|
| C | 10 | 9 | 8 |
| D | 10 | 9 | 8 |
| B | 0 | 1 | 0 |
| A | 0 | 0 | 1 |

## Bölümler

Aşağıdaki kodlar iş emri sayfasının üstüne dört düğme ekler: **Enjeksiyon**, **Blister**, **Karışım**, **Dolum**.

- Bölüme basınca yalnız o bölümün iş emirleri listelenir.
- Aynı düğmeye tekrar basınca bütün iş emirleri görünür.
- Yeni iş emri seçili bölüme kaydedilir; bölüm seçilmediyse program uyarır.
- Listeye "Bölüm" sütunu gelir. Veritabanında değişiklik gerekmez.

## Kodlar

Dosya: `AsterSTIsEmriFormu.cs`

Satıra gitmek için **Ctrl+G**. Sırayı bozma: sondan başa doğru gidiyor, böylece satır numaraları kaymıyor.

### 1) Satır 394: `null, "-",` yerine

```csharp
null, bolum,
```

### 2) Satır 387'deki `{` işaretinin altına

```csharp
            if (bolum == "")
            {
                Uyar("Önce üstten bölümü seçin.");
                return;
            }
```

### 3) Satır 253'ün üstüne (`int gorunen`)

```csharp
                if (bolum != "")
                    isEmirleri.DefaultView.RowFilter = $"Departman = '{bolum}'" + (kelime == "" ? "" : $" AND ({isEmirleri.DefaultView.RowFilter})");
```

### 4) Satır 243'ün üstüne (`// Arama yalnız listeyi`)

```csharp
        // Basılan bölümün iş emirleri listelenir; aynı bölüme tekrar basınca hepsi görünür.
        private void BolumSec(string ad)
        {
            bolum = bolum == ad ? "" : ad;
            foreach (Button b in bolumler) b.BackColor = b.Text == bolum ? Color.FromArgb(75, 200, 233) : Color.White;
            if (secili != null) Temizle();
            Suz();
        }

```

### 5) Satır 229'un altına

```csharp
                Goster("Departman", "Bölüm", 9);
```

### 6) Satır 149'un altına

```csharp
                for (int i = 0; i < bolumler.Length; i++) bolumler[i].Location = new Point(x0 + i * 156, y0 + 12);
```

### 7) Satır 135: `y0 + 14` yerine

```csharp
y0 + 58
```

### 8) Satır 123: `EnAzBoy = 620` yerine

```csharp
EnAzBoy = 664
```

### 9) Satır 114'ün altına

```csharp
            bolumler = new[] { "Enjeksiyon", "Blister", "Karışım", "Dolum" }.Select(ad =>
            {
                Button b = Dugme(this, ad, 0, 0, 150, 34, 11.5F, Color.White);
                b.Click += (o, e) => BolumSec(ad);
                return b;
            }).ToArray();
```

### 10) Satır 46'nın altına

```csharp
        private readonly Button[] bolumler;
        private string bolum = "";
```

## Kontrol listesi

- [ ] Program hatasız derleniyor
- [ ] Dört düğme sayfanın üstünde görünüyor
- [ ] Bölüm seçmeden Kaydet'e basınca uyarı çıkıyor
- [ ] Yeni iş emri seçilen bölümde listeleniyor
- [ ] Düğmeye tekrar basınca bütün iş emirleri görünüyor
- [ ] Plan onayı eskisi gibi çalışıyor
