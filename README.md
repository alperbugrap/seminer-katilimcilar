# Git ve GitHub Semineri — Katılımcı Listesi

BANÜ Yazılım Mühendisliği · 10 Aralık 2026

Bu repo seminerdeki canlı etkinlik için açıldı. Amacı basit: **ilk Pull Request'ini açmak.**
Her katılımcı `katilimcilar/` klasörüne kendi adına bir dosya ekler ve bir Pull Request gönderir.
Merge edilen her PR, GitHub profilinde ilk açık kaynak katkın olarak kalır.

## Adımlar (Git ile)

1. Sağ üstteki **Fork** düğmesine bas. Repo kendi hesabına kopyalanır.
2. Kendi fork'unu bilgisayarına indir ve bir branch aç:

   ```bash
   git clone https://github.com/<kullanici-adin>/seminer-katilimcilar.git
   cd seminer-katilimcilar
   git switch -c ekle/<adsoyad>
   ```

3. `katilimcilar/ornek.md` dosyasını kopyala, kendi adınla kaydet ve içini doldur:

   ```bash
   cp katilimcilar/ornek.md katilimcilar/<adsoyad>.md
   ```

4. Commit'le ve gönder:

   ```bash
   git add katilimcilar/<adsoyad>.md
   git commit -m "Katılımcı listesine <Ad Soyad> ekle"
   git push -u origin ekle/<adsoyad>
   ```

5. GitHub'da fork'unun sayfasında çıkan sarı **Compare & pull request** düğmesine bas, kısa bir açıklama yaz ve **Create pull request** de.

## Adımlar (Git kurulu değilse, sadece tarayıcıyla)

1. **Fork** düğmesine bas.
2. Fork'unda `katilimcilar` klasörüne gir, **Add file › Create new file** de.
3. Dosya adına `<adsoyad>.md` yaz, `ornek.md` içeriğini yapıştırıp kendi bilgilerinle doldur.
4. **Commit changes** de, ardından çıkan **Contribute › Open pull request** ile PR'ı aç.

## Kurallar

- **Dosya adı:** küçük harf, Türkçe karakter ve boşluk yok, kelimeler arasında tire. Örnek: `ayse-yilmaz.md`, `mehmet-can-oz.md`
- **Sadece kendi dosyanı ekle.** Başkasının dosyasına ya da README'ye dokunma; böylece PR'lar birbiriyle çakışmaz.
- **Kişisel bilgi paylaşma:** telefon, öğrenci numarası, adres yazma. Ad, bölüm ve ilgi alanı yeterli.

## Takıldın mı?

| Hata | Çözüm |
| --- | --- |
| `Authentication failed` / parola soruyor | GitHub parola kabul etmiyor: `gh auth login` ya da tarayıcı penceresiyle giriş |
| `Author identity unknown` | `git config --global user.name "Ad Soyad"` ve `git config --global user.email "e-posta"` |
| `fatal: not a git repository` | Yanlış klasördesin: `cd seminer-katilimcilar` |
| Commit sonrası garip bir editör açıldı (Vim) | `Esc`, sonra `:wq` yazıp Enter |

## Devam etmek için

- [Pro Git kitabı (Türkçe)](https://git-scm.com/book/tr/v2)
- [Learn Git Branching](https://learngitbranching.js.org/?locale=tr_TR) — ev ödevi: "Main" bölümünün ilk dört seviyesi
- [GitHub Student Developer Pack](https://education.github.com/pack)
