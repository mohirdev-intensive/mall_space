# Mall Portal — dastlabki PRD

0.2 · 2026-12-19 · F1 dastlabki talablari. [Manbalar va suhbat](brainstorm/01-birinchi-suhbat.md) · [Ochiq savollar](OPEN_QUESTIONS.md)

## Joriy modul — F1. Bosh sahifa
Har bir modul §5 dagi tartibda 6 fazadan o‘tadi. [F1 muhokamasi](brainstorm/02-bosh-sahifa.md).

**2026-12-16 · Dasturchi tanlovi** — [04E](https://www.figma.com/design/mtJ8NJ3rU7hYbh0G2YMdzF?node-id=19-2) · [Desktop va mobil ko‘rinish](brainstorm/f1-04-bright.jpg). 04E — uslub namunasi. 2026-12-19 kuni dasturchi Andoza Canvas 3-versiyasidagi fasadli desktop va mobil maketlarni tasdiqladi. Avvalgi HTML prototipi alohida namuna bo‘lib qoladi.

**2026-12-18 · Dasturchi yangilagan ustuvorlik** — Bosh sahifaning asosiy vazifasi — xaridorga aksiyalar va top mahsulotlarni ko‘rsatish. Do‘konni oson topishga yo‘naltiruvchi vosita, mahsulot bo‘yicha do‘kon izlash, ish vaqti, manzil va bino ichida yo‘l topish saqlanadi.

**Birinchi demo** — B varianti — namunaviy ma’lumotlar bilan interaktiv demo. Aksiyalar va top mahsulotlar ko‘rsatiladi. Do‘kon qidiruvi, kategoriya filtri, do‘kon kartochkasini ochish va do‘konni xaritada ko‘rish ishlaydi.

TZ I §3 bo‘yicha bosh sahifada banner, ish vaqti, manzil, aloqa, do‘kon qidiruvi va aksiyalar bo‘ladi.

**F1 demo sinov mezonlari · 2026-12-18, dasturchi tasdiqladi (#16)**

1. Sahifa ochilishi bilan aksiyalar va top mahsulotlar ko‘rinadi.
2. Mahsulot bosilganda narxi, tavsifi va sotuvchi do‘kon ko‘rinadi.
3. Aksiyadan tegishli do‘konga 1–2 bosishda o‘tiladi.
4. Bosh sahifadan kerakli do‘kon 2–3 bosishda topiladi.
5. Do‘kon joylashuvini xaritada ko‘rish mumkin.
6. Bu amallar telefon va kompyuterda birdek qulay bajariladi.

Mezonlar namunaviy ma’lumotli demo uchun. Buyurtmachining qabul shartlari (#12) alohida ochiq.

**ASSUMPTION** — [F1 prototipi](../projects/mall-portal/prototype/index.html) uchun Sadaf Mall nomi, ish vaqti, aloqa, manzil, sxema, do‘konlar va aksiyalar uydirma. Suratlar generatsiya qilingan. Faqat o‘zbekcha demo, brend va shriftlar tasdiqlanmagan.

**2026-12-18 · Tasdiqlangan tartib** — header, aksiya banneri, top mahsulotlar, kategoriyalar, aksiyalar, xarita, ovqatlanish, markaz haqida va kontaktlar. 2026-12-19 — aksiya bannerida savdo markazi fasadi ko‘rinadi. Kafe rasmi ovqatlanish bo‘limida. [Desktop](brainstorm/f1-mall-1280.jpg) · [Mobil](brainstorm/f1-mall-390.jpg). **ASSUMPTION** — narxlar, mahsulot tanlovi va suratlar demo uchun vaqtinchalik. Dasturchi [AI yo‘riqnomasi](brainstorm/04-sadaf-mall-ai-prompts.md) asosida materiallarni yaratib beradi. Keyin ularni Andoza Canvas’ga joylaymiz.

**ASSUMPTION** — 4 qavat, 30 joy va koordinatalar demo taklifi. Real binoning fotosi va chizmasi berilmagan. AI materiallari faqat demo uchun. Haqiqiy obyekt uchun 1–3-savollar ochiq.

## 1. Muammo
Xaridor kerakli mahsulot turini bilishi mumkin, lekin uni qaysi do‘kon sotishini va qaysi qavatga borishni bilmaydi. Hozir bu muammo qanday hal qilinishi noma’lum.

## 2. Maqsad va muvaffaqiyat mezonlari
Markazni tanishtirish, xaridorni do‘konga yo‘naltirish va aksiyalarni dolzarb saqlash. TZ bo‘yicha asosiy ma’lumot 2–3 bosishda ochilishi, xarita to‘g‘ri joyni ko‘rsatishi kerak. Qidiruvdan kartochkaga o‘tish, aloqa bosishlari, aksiya ko‘rishlari, to‘ldirilgan kartochkalar ulushi va xarita xatolarini o‘lchash. Real tashrif alohida sanaladi.

## 3. Foydalanuvchilar
| Rol | Ehtiyoj |
|---|---|
| Xaridor | Do‘kon, manzil, aloqa va chegirmalarni topish |
| Ijarachi | O‘z do‘koni ma’lumotlarini yangilash |
| Ma’muriyat va kontent menejeri | Huquqlar va nashrni nazorat qilish |
| Marketing va tahlilchi | Qidiruv va aloqaga o‘tishlarni baholash |

## 4. Ssenariylar
- Xaridor sifatida «oyoq kiyim»ni tanlab, do‘konni xaritada ko‘raman va borishdan oldin telefon qilaman.
- Ijarachi sifatida chegirma muddatini kiritaman. Admin tasdiqlagach, aksiya ko‘rinadi va muddati tugagach faol ro‘yxatdan chiqadi.
- Tahlilchi sifatida qaysi qidiruvlardan keyin do‘kon kartochkasi ochilganini ko‘raman.

## 5. Dastlabki TZ §3 bo‘yicha MVP
| ID | Talab | Muhimlik |
|---|---|---|
| F1 | Aksiyalar, top mahsulotlar (dasturchi qo‘shimchasi), do‘kon qidiruvi, banner, ish vaqti, manzil va aloqa | Must |
| F2 | Nomi, kategoriya, qavat va kalit so‘z bo‘yicha qidiruv, xaritaga o‘tish | Must |
| F3 | Qavat tanlash, kattalashtirish, do‘konni rang bilan ajratish, telefonda bosish | Must |
| F4 | Tahrirlanadigan kartochka, foto, assortiment, ish vaqti, telefon, Telegram va joylashuv | Must |
| F5 | Aksiya shartlari, do‘kon, banner, muddat va avtomatik yakunlash | Must |
| F6 | Sayt bilan bir xil ma’lumotli bot, til, qidiruv, xarita havolasi, aksiyalar va aloqa | Must |
| F7 | Admin panel, qavatlar, do‘konlar, kontent, rollar, moderatsiya va o‘zgarishlar tarixi | Must |
| F8 | Tashrif, qidiruv, kartochka va aloqa bo‘yicha kunlik, haftalik, oylik hisobotlar | Must |

TZ I §4–5 bo‘yicha ijarachi faqat o‘z do‘konini o‘zgartiradi. Tasdiqlanmagan kontent chiqmaydi. Kabinetning birinchi versiyadagi chegarasi 7-savolda.

## 6. Sifat va qabul
Minimalistik premium ko‘rinish, haqiqiy foto, qisqa video taklifi. 360 px dan boshlab telefon, planshet va kompyuter, klaviatura va ekran o‘quvchi. UZ/RU interfeys, o‘zbekcha lotin va kirill qidiruvi. Mobil Lighthouse ≥80 kelishilgan sharoitda, oylik mavjudlik ≥99,5% maqsadi. Rollar, admin 2FA, audit, ma’lumotlarni himoyalash, kunlik zaxira va tiklash sinovi. CSV/Excel import, qo‘llanma, 2 soatlik trening va kamida 30 kunlik xato tuzatish kafolati so‘ralgan.

## 7. MVPdan tashqari
TZ I §9 bo‘yicha QR nuqtasidan yo‘l chizish va to‘liq mahsulot katalogi keyingi bosqichda. Buyurtma, bron, to‘lov, yetkazish va sodiqlik dasturi undan keyin.

## 8. Sahifalar
Bosh sahifa, katalog, qavat xaritasi, do‘kon kartochkasi, aksiyalar, markaz haqida va aloqa, admin panel va hisobotlar. Bot alohida kanal.

## 9. Texnik yo‘nalish
3-fazada belgilanadi.

## 10. Xavf va taxminlar
- **ASSUMPTION** — 2-xabardagi «to‘lov moslashgan» qurilmalarga moslashishni anglatadi. TZ I §9 to‘lovni keyinga qo‘yadi.
- **ASSUMPTION** — kategoriya ro‘yxatni ochadi, do‘kon tanlansa tegishli qavatdagi zona ajraladi. Barcha mos zonalarni birga ko‘rsatish aniqlashtiriladi.
- **ASSUMPTION** — bot dastlab mobil sayt xaritasini ochadi. Mini App muddati tasdiqlanmagan.
- Haqiqiy reja va reyestr berilmagan. Demo nomlari va joylashuvlari uydirma bo‘ladi. Noto‘g‘ri reja xaridorni adashtirishi mumkin.
