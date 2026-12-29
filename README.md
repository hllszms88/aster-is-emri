# İş emri bölümleri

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
