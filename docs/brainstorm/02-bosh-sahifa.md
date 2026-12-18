# 02 — Bosh sahifa · 2026-12-15

Dasturchi birinchi natijani tezroq ko‘rish uchun TZ §3 dagi har bir modulni alohida 6 fazadan o‘tkazishga qaror qildi. F1 yakunlangach F2 katalogidan davom etamiz.

[Ochiq savollar](../OPEN_QUESTIONS.md) 14–16 bo‘yicha avval tashrifchining asosiy vazifasini tanlaymiz. Masalan, u markazga borishdan oldin ish vaqtini tekshirishi yoki aniq do‘konni izlashi mumkin. Qaysi vazifani 2–3 bosishda bajarishni sinaymiz? Qidiruv va aksiyalar uchun vaqtincha demo ma’lumot ishlatish muhokama uchun taklif.

## 2026-12-15 — Birinchi ekran va ranglar

Dasturchi ko‘rgan saytlarda bosh sahifadan barcha asosiy bo‘limlarga yo‘l bor, ko‘p amallar 2–3 bosishda bajariladi. F1 uchun TZdagi olti talab saqlanadi. Ilhom manbalari — Dubai Mall, The Grove, Marina Bay Sands, Jewel Changi va Chadstone. Dubai Mall shriftlarini Research fazasida aniqlash va foydalanish huquqini tekshirish kerak. Maxsus ikonlar ishlatiladi. «siker»ni stiker deb tushundik, aniqlashtirish ochiq.

Taklif — «Sadaf Mall» demo nomi, vaqtinchalik generatsiya qilingan rasmlar. Dasturchi taklif qilgan 60/30/10 nisbatida oq #FFFFFF asos, och kulrang #F2F3F5 bo‘limlar va to‘q yashil #00665B qidiruv hamda faol elementlar uchun. Oq va yashil kontrasti 6,88:1. Nisbat taxminiy. Rang va nom buyurtmachi bilan tasdiqlanmagan.

## 2026-12-16 — [HTML prototip](../../projects/mall-portal/prototype/index.html)

Birinchi ekranda ish vaqti, manzil, aloqa va qidiruv bor. Banner ostida olti yo‘nalish joylashgan. Telefonda manzil «Aloqa» orqali ochiladi. Sinov uchun «oyoq kiyim» deb qidirib, Qadam do‘konining joyini toping. Aksiyadan do‘konga o‘tishni ham tekshiring. Suratlar, aloqa va xarita demo uchun. Shriftlar vaqtincha Georgia va Arial.

## 2026-12-16 — Olti yangi yo‘nalish

Dasturchiga avvalgi HTML dizayn yoqmadi. [Figma](https://www.figma.com/design/mtJ8NJ3rU7hYbh0G2YMdzF?node-id=2-2) · [Importdan oldingi ko‘rinish](f1-concepts.jpg). Har bir juftlik 1280 va 390 px. 01 qidiruv, 02 moda, 03 chegirma, 04 kafe, 05 kino, 06 oilaviy dam olish. Barchasi taklif. Manzil, ish vaqti, aksiyalar, qavat va seanslar namunaviy. Qaysi variantni davom ettirish ochiq. Figma importni tasdiqladi, tarif limiti sabab yakuniy qatlamlar tekshirilmadi.

## 2026-12-16 — 04 rang sinovi

Dasturchi 04 ni ma’qul ko‘rdi. [Figma](https://www.figma.com/design/mtJ8NJ3rU7hYbh0G2YMdzF?node-id=8-2) · [Chrome ko‘rinishi](f1-04-mono.jpg). Oq fon, #F1F1F1 bo‘lim, qora tugma va oq-qora suratlar. Yakuniy ranglar ochiq.

## 2026-12-16 — 04C sokin ranglar

[Figma](https://www.figma.com/design/mtJ8NJ3rU7hYbh0G2YMdzF?node-id=12-2) · [Ko‘rinish](f1-04-soft.jpg). 04B interfeysi saqlandi. Suratlarda rang to‘yinganligi qahva uchun 53%, sumka uchun 38%, kurtka uchun 32%, krossovka uchun 24% darajasiga tushirildi. Ikkala o‘lcham Figma’da tekshirildi. Yakuniy tanlov ochiq.

## 2026-12-16 — 04D

[04D](https://www.figma.com/design/mtJ8NJ3rU7hYbh0G2YMdzF?node-id=15-2) · [Chrome ko‘rinishi](f1-04-light.jpg). Yorqinlik 0,97 dan 1,045 ga ko‘tarildi. To‘yinganlik 04C bilan bir xil.

## 2026-12-16 — 04E

[04E](https://www.figma.com/design/mtJ8NJ3rU7hYbh0G2YMdzF?node-id=19-2) · [Chrome ko‘rinishi](f1-04-bright.jpg). To‘rtta suratda yorqinlik 1,045 dan 1,125 ga ko‘tarildi. To‘yinganlik qahva, sumka, kurtka va krossovkada mos ravishda 72%, 56%, 49%, 41%. Interfeys o‘zgarmadi.

## 2026-12-16 — Dasturchi 04E ni tanladi

[04E](https://www.figma.com/design/mtJ8NJ3rU7hYbh0G2YMdzF?node-id=19-2) Figma tarixida 2433528114530192063 versiyasi sifatida saqlandi. [04D](f1-04-light.jpg) va [04E](f1-04-bright.jpg) ko‘rinishlari taqqoslash uchun saqlangan. Dizayn tanlovi yakunlandi. Kamchiliklar va funksionallik bo‘yicha aniq vazifalarni dasturchi keyin beradi.

## 2026-12-17 — 04E bosh sahifa tekshiruvi

[04E saqlangan tasvir](f1-04-bright.jpg) bilan [TZ](../../projects/mall-portal/inputs/tz/TZ_UZ_RU.md) I va II §3 solishtirildi. Figma so‘rov limiti tufayli jonli fayldagi keyingi o‘zgarishlar tekshirilmadi. I §3 da aloqa ham bor. Maket o‘zgartirilmadi.

| F1 talabi | Desktop | Mobil |
|---|---|---|
| Banner | Sadaf Café, 3-qavat, 12:00 gacha −20% | Xuddi shu taklif va menyu tugmasi |
| Ish vaqti | Yuqorida va pastda 10:00–22:00 | Ikkala joyda ham bor |
| Manzil | Pastda Toshkent, Sadaf ko‘chasi, 12 | Pastda to‘liq manzil bor |
| Aloqa | Pastda info@sadaf.example, demo | Xuddi shu demo email |
| Do‘kon qidiruvi | Do‘kon yoki brend qidirish maydoni | Lupa bor, ochilgan holati ko‘rsatilmagan |
| Aksiyalar | 3 ta taklif, do‘kon, qavat, chegirma va «Barchasi» | Shu ma’lumotlar ro‘yxatda |

### Mijoz so‘zlari va sayt bo‘yicha talablar

- [1-xabar](../../projects/mall-portal/inputs/transcripts/01-ovozli-xabar.md) — markazni tanishtirish zaif. Birinchi ikki blok ovqatlanish haqida. Desktop menyusida «Do‘konlar» va «Xarita» bor. Mobil menyu yopiq. Kiyim, poyabzal, kosmetika bo‘yicha qidirish va tanlangan do‘konni qavatda ajratish F2–F3 da tekshiriladi.
- [2-xabar](../../projects/mall-portal/inputs/transcripts/02-ovozli-xabar.md) — real markaz fotosi va dron videosi ko‘rinmaydi. TZ I §2 da bor, bosh sahifaga joylash majburiyligi belgilanmagan (#3). Yangiliklar ko‘rinmaydi, F1 majburiy ro‘yxatida yo‘q. Do‘kon telefoni va Telegram F4 ga, aksiya shartlari va muddati F5 ga tegishli.
- [3-xabar](../../projects/mall-portal/inputs/transcripts/03-ovozli-xabar.md) — sodda ranglar va bo‘sh joy minimalist ko‘rinishga mos. Premium taassurot subyektiv.
- TZ I §6, §8 — desktopda UZ/RU, mobilda UZ ko‘rinadi. Prototipda 2–3 bosish (#14–16), til almashishi, lotin/kirill qidiruvi va natijalarni tekshirish kerak. Ishlaydigan saytda 360 px, planshet, brauzerlar, klaviatura, ekran o‘quvchi, tezlik va analitika alohida sinaladi.

### Keyingi muhokama uchun taklif (tasdiqlanmagan)

04E uslubini saqlab, markazni birinchi ekranda tanishtirish. Taklif etilgan tartib — aloqa bilan header, markaz surati yoki videosi tushirilgan banner, do‘kon kategoriyalari, xaritaga kirish, aksiyalar, ovqatlanish, markaz haqida ma’lumot va kontaktlar (telefon, Telegram, manzil). Mobil qidiruv va menyuni ham ko‘rib chiqamiz. Dizayn o‘zgarmadi.

## 2026-12-17 — Taklif demo uchun qabul qilindi

Dasturchi yuqoridagi tartibni ma’qulladi. Avval [suratlar va chizmalar](04-sadaf-mall-ai-prompts.md) asosida materiallarni o‘zi yaratadi. Keyin 04E ga joylashtiramiz. Dastlabki uch kadr H01, H02, H05. Canvas o‘zgarmadi.

## 2026-12-18 — 14-savol
Xaridorning asosiy vazifasi — kerakli do‘konni va uning joylashuvini oson topish. Mahsulot bo‘yicha do‘kon topish, aksiyalarni ko‘rish, markaz haqida ma’lumot olish (ish vaqti, manzil) va bino ichida yo‘l topish ham kerak. Birinchi demo ko‘lami va sinov mezonlari hali ochiq.

## 2026-12-18 — 14-savolga tuzatish va 15-savol javobi
Bosh sahifaning asosiy vazifasi — xaridorga aksiyalar va top mahsulotlarni ko‘rsatish. Do‘konni oson topishga yo‘naltiruvchi vosita, mahsulot bo‘yicha do‘kon izlash, ish vaqti, manzil va bino ichida yo‘l topish saqlanadi.

B varianti — namunaviy ma’lumotlar bilan interaktiv demo. Aksiyalar va top mahsulotlar ko‘rsatiladi. Do‘kon qidiruvi, kategoriya filtri, do‘kon kartochkasini ochish va do‘konni xaritada ko‘rish ishlaydi. Keyingi savol — sinov mezonlari.

## 2026-12-18 — 16-savol va 04E tekshiruvi
Dasturchi [PRD](../PRD.md) dagi olti demo mezonini tasdiqladi. Saqlangan 04E tasvirida ikkala ekranda ham nonushta aksiyasi bor, top mahsulotlar ko‘rinmaydi. Taklif — ixcham aksiya banneri va darhol uning ostida top mahsulotlar. Fasadni «Markaz haqida» bo‘limiga ko‘chirish hali kelishilmagan. Bosishlar sonini interaktiv demoda tekshiramiz.

## 2026-12-18 — To‘qqiz bo‘lim tasdiqlandi
[Desktop](f1-04e-1280.jpg) va [telefon](f1-04e-390.jpg) eskizlari Andoza Canvas’dagi mall-portal loyihasiga qo‘shildi (2-versiya). Aksiya banneri H01/H02 o‘rnini egallaydi. Bino surati «Markaz haqida» bo‘limiga o‘tdi. Hozirgi atrium vaqtinchalik. H01/H02 birinchi ekran uchun talab qilinmaydi. Top mahsulotlar 561 va 521 px dan boshlanadi. Bosishlar va qulaylik hali sinalmadi.

## 2026-12-19 — Fasad va aksiya
Nonushta banneri saytni kafega o‘xshatgan. 3-versiyada [demo fasad](H01-facade-wide.png) va qishki aksiya birga ko‘rsatiladi. [Desktop](f1-mall-1280.jpg) va [mobil](f1-mall-390.jpg) uchun bitta keng surat ishlatildi. Mobil kadrda ham kirish eshigi ko‘rinadi.

Dasturchi 3-versiyadagi ikkala maketni tasdiqladi. F1 Brainstorm yakunlandi. Interaktiv sinovlar va yakuniy suratlar hali oldinda.
