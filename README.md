# SQL ve Python Çalışmalarım

Yazılım öğrenme sürecimdeki günlük notlarım, alıştırmalarım ve mini projelerim.

## 1. Gün Notları (10 Aralık 2026)

### Dosya Uzantıları
- `.py` → Python kod dosyası
- `.sql` → MySQL / veritabanı sorgu dosyası

### Temel Python Kuralları
- **Değişken:** Veriyi sakladığımız etiketli kutu (`harcama = 1000`).
- **print():** Ekrana çıktı yazdırır. Tırnak içindekini düz yazı, tırnaksız değişkenin ise değerini yazar.
- **if / else:** Koşula göre karar verir; satır sonuna noktalı virgül değil, iki nokta (`:`) konur.
- **Liste ve for döngüsü:** Birden fazla veriyi köşeli parantezle (`[...]`) tutar, `for` ile her birini sırayla kontrol ederiz.

### İlk Çalışan Örneğim
```python
harcamalar = [250, 800, 150, 1200]

for harcama in harcamalar:
    if harcama > 500:
        print(harcama, "Yüksek harcama")
    else:
        print(harcama, "Normal harcama")
     
