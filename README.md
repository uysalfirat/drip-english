# Drip English

**İşini Türkçe yap, İngilizceye damla damla alış.**

Yapay zekâya sorunu Türkçe sorarsın. Cevap da Türkçe gelir, ama içindeki basit cümleler İngilizcedir. Ders, kelime listesi ve süre hedefi yoktur.

> **Sen:** Yazıcı ilk katmanı tutmuyor, ne yapayım?
>
> **Asistan:** Önce tablayı izopropil alkolle sil. *A dirty plate is a very common cause.* Sonra nozulu biraz yaklaştır. Yine tutmazsa tabla sıcaklığını 5 °C artır. İlk katmanda fanı kapalı tut. *Test it with a small print first.*

Daha fazlası: [examples.md](examples.md)

## Nasıl çalışır?

- Zaten söylenecek basit cümleler İngilizce yazılır. Ölçüler, zorunlu adımlar ve uyarılar B1 seviyesine kadar Türkçe kalır.
- Her kelimenin yanında çevirisi yoktur. Anlam, çevredeki Türkçe cümlelerden çıkar.
- Arada senden tek bir İngilizce cümle ister. Atlayabilirsin.
- İngilizce yazarsan yalnız en önemli hatanı tek satırda düzeltir.
- Sağlık, hukuk, para ve güvenlik konularında tamamen Türkçe konuşur.

## Kurulum

**Claude:** `drip-english` klasörünü ZIP yap ve skill olarak yükle. Güncel adımlar [Claude yardım sayfasında](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

Claude bir skill'i ilgili gördüğünde açar. Her sohbette çalışsın istersen kişisel tercihlerine şu satırı ekle:

```text
Bana verdiğin her cevapta drip-english skill'ini kullan. Seviyem B1.
```

**Diğer yapay zekâlar:** [SKILL.md](drip-english/SKILL.md) dosyasında `# Drip English` başlığından sonrasını kopyala ve özel talimatlar bölümüne yapıştır. Karakter sınırına takılırsan örnekleri çıkar.

## Komutlar

| Yaz | Ne olur? |
| --- | --- |
| Türkçe | O sohbette İngilizce durur |
| Eko | İngilizce cümleler kalır, soru ve düzeltme olmaz |
| Daha az / daha çok | İngilizce miktarı değişir |

## İsteğe bağlı: kelime kartı widget'ı

Sohbette kelime listesi yoktur. Kelimeleri ayrıca tekrar etmek istersen telefonunun ana ekranına küçük bir kart koyabilirsin. Kelimeler hazır bir listeden gelmez, Claude onları senin seviyene, işine ve ilgi alanlarına göre seçer. Bunun için Claude uygulaması ve ücretli bir Claude planı gerekir. Claude'a yapıştıracağın metin: [widget](widget/README.md)

## Bilmen gerekenler

- Bu bir kurs değildir ve sınava hazırlamaz.
- Oranlar deneme ayarıdır, bilimsel olarak ölçülmedi.
- Yapay zekâ kuralları bazen kaçırabilir. Olursa "daha az" veya "Türkçe" yaz.
- Kurallar her sohbette okunduğu için kullanım limitinden biraz harcar.

## Dayandığı araştırmalar

- Ana dildeki metne yerleştirilen yabancı kelimeleri okuyucular bağlamdan tahmin edebildi: [Renduchintala ve diğerleri, 2019](https://aclanthology.org/W19-4439/). Çalışma cümleleri değil, kelimeleri değiştiriyor.
- Açıklamalı okuma daha çok kelime öğretti, ama metin içine yazılan açıklama en zayıf türlerdendi: [Yanagisawa ve diğerleri, 2020](https://doi.org/10.1017/S0272263119000688). Bu yüzden çeviri yalnız gerektiğinde var.

## Katkı

En çok işe yarayan katkı, kuralların bozulduğu gerçek bir örnek. Issue aç, soruyu ve cevabı yaz. Kişisel bilgilerini ve iş bilgilerini çıkar.

---

## In English

A skill for Turkish speakers who want to get used to English while they use an AI assistant for normal work. The assistant answers in Turkish and writes some of its simple sentences in English. There are no lessons, no word lists and no deadlines. Critical steps, numbers and warnings stay in Turkish up to B1 level.

To install it in Claude, zip the `drip-english` folder and upload it as a skill. For other assistants, paste the rules into the custom instructions. To adapt it to another language, replace the Turkish parts and the examples.

Optional: the [widget](widget/README.md) folder has a prompt for a flashcard widget on your phone's home screen. Claude picks the words for your level, job and interests. It needs the Claude app and a paid Claude plan.

## Lisans

MIT
