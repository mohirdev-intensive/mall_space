# Sadaf Mall · AI uchun suratlar va me’moriy chizmalar topshirig‘i

**Toshkent · uydirma savdo markazi · 01-nashr · 17.12.2026**

## 1. Birinchi marta qanday ishlataman?

Faylni butunlay AI suhbatiga biriktiring. Avval quyidagi xabarni yuboring.

> Faylni oxirigacha o‘qi. Sen Sadaf Mall loyihasining arxitektura vizualizatori, fotografi va xarita chizuvchisisan. Men bilan o‘zbekcha gaplash. Hozir faqat H01 uchun bitta tayyor surat yarat. Fayldagi bino tavsifi, kamera, format, cheklovlar va H01 promptini birgalikda qo‘lla. Natijani alohida rasm sifatida ber. Izohda ID, haqiqiy piksel o‘lchami va ko‘rinadigan nomuvofiqliklarni yoz. Rasm chiza olmasang, imkoniyatingni ayt. Keyingi ID ga men tanlagan kadrni qayta biriktirganimdan so‘ng o‘t.

**Keyingi xabar namunasi**

> Ilovadagi H01 v02 ni asosiy namuna qilib ol. H02 ni yarat. Fasad, eshiklar soni, konstruksiya, yorug‘lik va rangni saqla. Faqat kadrni mobil formatga mosla. Bitta rasm qaytar.

**Xarita uchun matn yoki kod bilan ishlaydigan AI’ga**

> Shu fayl asosida M01 ni yarat. 6–8-bo‘limdagi koordinatalardan foydalan. Natijani mustaqil, tahrirlanadigan SVG va UTF-8 CSV fayllari sifatida ber. Fayl biriktira olmasang, to‘liq manba matnini ikkita kod blokida yoz. Chizma uchun tasvir generatoriga murojaat qilma. Sinov natijasini oxiriga qo‘sh. Boshqa qavatga o‘tma.

### Qaysi ishni qachon bajarish kerak?

1. **Binoni tanlash.** H01 dan 2–3 variantni alohida yaratish mumkin. Bittasini tanlang. So‘ng H02, H03, H04, H05 va H06. H01 fasadga, H05 ichki makonga asos bo‘ladi. Yangi suhbatda fayl bilan birga shu ikki rasmni ham yuboring.
2. **Birinchi homepage paketi.** H01, H02, H05, C01–C06, M01 dan olingan P01, A01–A03 va D01. 04E’dagi mahsulot rasmlari sizga yoqsa, A01–A03 va D01 ni qayta yaratish shart emas. Bu holda avvalgi rasmlarni qayta ishlatishimizni ayting.
3. **Qolgan sahifalar.** H03–H12, D02–D04, A04, V01–V02, keyin kerak bo‘lgan ijarachilarning S va I kadrlari. Avval S104 va I104 bilan qidiruvdan do‘kon kartasigacha bo‘lgan ssenariyni sinang.
4. **Xarita.** M01 tekshiruvdan o‘tgach, M02, M03, M04 ni bittadan yarating. Keyin P01–P03, zarur bo‘lsa B01–B08. Barcha suratlarni birdan generatsiya qilish shart emas.
5. Har natijani darhol saqlang. Bir faylga bir nechta kadrni jamlamang. Bitta yo‘nalish tasdiqlangandan keyin boshqa kadrlarda faqat so‘ralgan o‘zgarishni qiling.

### Loyiha chegarasi

Haqiqiy buyurtma talablari asosidagi o‘quv loyihasi. Sadaf Mall, uning binosi, do‘konlari, o‘lchamlari, takliflari va joylashuvi badiiy demo. Ishlar portfolioda “AI yordamida yaratilgan konsept” deb ko‘rsatiladi. Haqiqiy obyektga bog‘lamang. Chizmalar faqat sayt va interaktiv demo uchun. Qurilish, yong‘in xavfsizligi, evakuatsiya yoki real navigatsiya uchun qo‘llamang.

**Talabdan kelgan qismlar.** Minimalistik premium uslub, markaz ko‘rinishi, qisqa dron tasviri, qavat xaritasi, do‘konlar, kategoriyalar va aksiyalar. Mijoz real foto istagan. Sun’iy tasvirlar sinov loyihasidagi o‘rinbosar. Real ishga tushirishda tasdiqlangan materiallar kerak bo‘ladi.

**Ijodiy taklif.** Quyidagi to‘rt qavat, fasad, interyer, geometrik tizim va ijarachilar ushbu demo uchun tanlangan. 04E maketida ko‘rsatilgan qavatlar saqlangan. Avvalgi bir qavatli HTML namunasidan boshqa binoga oid ma’lumot ko‘chirmang.

## 2. Barcha tasvirlar uchun yagona tavsif

**Har suratning to‘liq prompti** quyidagi umumiy blok, tegishli ID matni, unga ko‘rsatilgan namuna va cheklovlardan tuziladi. Butun fayl yuborilsa, AI bularni o‘zi birlashtirsin. Faqat bitta prompt maydoni bo‘lsa, umumiy blok va kerakli ID matnini birga nusxalang. Inglizcha bloklar bevosita tasvir modeliga beriladi.

```text
Photograph a fictional contemporary shopping centre in Tashkent, Uzbekistan. Create one believable commissioned architectural or retail photograph, edge to edge. Preserve the same physical place across the series. Use the supplied approved images as identity references. Follow the individual shot for lens, framing and time of day. Show only details that could actually appear from this viewpoint.

EXTERIOR. One low rectangular four-storey building, width 120 m east to west, depth 80 m north to south. Flat roof, parapet 21 m high, no tower. The public front faces south. Looking north at the facade, west is on the left. Warm ivory honed limestone with fine horizontal joints, softly rounded bronze trim, pale champagne anodised aluminium vertical fins, neutral low-reflection glass. A single central glazed portal 24 m wide and 10 m high with a shallow, gently curved champagne canopy projecting 4 m. Exactly three pairs of glazed doors under it. Each wing has six equal vertical facade bays; read four occupied levels. An unlettered ivory sign band above the portal. One centred oval skylight over the atrium, visible only from high angles. Pale rectangular stone paving, two matching low oval planters with plane trees to either side of the entrance, clear middle approach. Dry streets, restrained contemporary Central Asian city blocks beyond, no identifiable landmark. No invented extra entrance on the front.

INTERIOR. Main entrance leads north to a central rectangular atrium with subtly rounded trim, open over four levels beneath a single oval skylight. A continuous ivory balcony edge and clear glass balustrades with thin champagne rails on each upper level. Travertine columns, warm oak reveals, matte pale terrazzo with small grey flecks. East and west escalator pairs flank the central space. Lift lobbies at the outer east and west edges. Ground floor has a low curved ivory information desk just south of the atrium, offset to the east. On the west side place one tall indoor olive tree in a stone planter. No water feature. From ground level looking north, show at most three upper galleries. Respect camera visibility and occlusion. Keep shop-specific colours inside the shop.

ART DIRECTION. Bright but textured whites, soft daylight with credible contact shadows, warm highlights, restrained saturation, deep neutral blacks, natural skin and material texture. Keep the product or building immediately legible at thumbnail size. Calm, editorial, modern and welcoming. Straight verticals for architecture, plausible perspective, no extreme wide-angle distortion. When people are requested use a few anonymous adults in everyday Tashkent clothing, realistic scale and gestures, no prominent faces. In product shots show only the assigned product and props. No mall backgrounds for studio still lifes.

EXCLUDE. No typography, numerals, sale badges, logos, imitation brand patterns, watermarks, legible car plates, QR codes, UI, captions, borders, photo grids or mockups. Leave physical sign panels blank. No fantasy palace, excessive gold, neon cast, blown-out skies, fake HDR, artificial plastic surfaces, repeated people, warped rails, floating objects or mirrored storefronts. Do not paste reference screenshots into a new image.
```

**04E bilan uyg‘unlik.** Oq fon, och kulrang bo‘limlar va qora tugmalar saytning o‘zida chiziladi. Rasmlardagi ranglar tabiiy va biroz sokin bo‘lsin. Sarlavha, telefon, manzil, do‘kon nomi, qavat, narx, chegirma, sana va UZ/RU matnlari keyin interfeysga kiritiladi. Foto ustiga matn bosmang. Arxitektura chizmasidagi texnik ID bundan mustasno.

**Formatlar.** O‘lchamlar istalgan eksport o‘lchami. Model bunday o‘lcham bermasa, eng yaqin nisbatdagi eng katta asl faylni saqlang. Rasmni cho‘zmang. PNG yoki yuqori sifatli JPEG, sRGB. Har tomonda kamida 8% kesish zaxirasi. Asosiy obyektni chetga tiramang. 04E’da bannerning rasm qismi alohida va tepa burchaklari yumaloq. Muhim detalni yuqoridagi burchaklarga qo‘ymang. Yumaloqlikni sayt beradi.

## 3. Bosh sahifa, markaz haqida va aloqa uchun suratlar

| 04E dagi joy | Material | Qo‘llash |
|---|---|---|
| Header, footer | H09 ixtiyoriy | Asosiy navigatsiya, telefon va ish vaqti jonli matn |
| Birinchi ekran | H01 / H02 | Desktop va telefon uchun mustaqil kadr, chapda matn alohida |
| To‘liq enli muqobil banner | H03 yoki V01 | Matn uchun chap tomonda tinch fon |
| Kategoriyalar | C01–C06 | Oltita bir xil o‘lchamli muqova |
| Xarita | P01 | M01 dan olinadigan kichik ko‘rinish |
| Aksiyalar | A01–A03 | Gorizontal karta va kvadrat mobil kesim |
| Ovqatlanish | D01–D04 | 04E’dagi nonushta shu yerga ko‘chadi |
| Markaz haqida | H05, H04, H06 | Atrium, tungi fasad, bino va atrof |
| Borish va xizmatlar | H07–H12 | Kirish, yo‘nalish va qulayliklar |

Har bir sarlavhada faylning asosiy nomi bor. Masalan, H01 uchun `H01-facade-v01.jpg`. “Namuna” ustida ko‘rsatilgan rasmni biriktiring. Tasdiqlanmagan suratni keyingi kadr uchun asos qilib olmang.

### H01 · Asosiy fasad · `H01-facade`

**1:1 · 2400×2400** · Namuna — birinchi kadr, tashqi namuna talab qilinmaydi.

> Stand on the centre line of the south plaza, 65 m from the doors, camera 1.6 m high, 35 mm tilt-shift look. Frame the entire entry portal and the first two bays on each side. Place the canopy at 52% of image height, the blank sign band inside the middle third. Leave sky above the roof and show the stone paving leading to the doors. Late afternoon sun from the southwest grazes the left wing. Three adults approach at different distances. The architecture is the subject.

### H02 · Mobil banner · `H02-mobile`

**4:5 · 2000×2500** · Namuna — H01.

> Reframe the approved front view vertically, from the same axis and at the same instant. Include roofline, blank sign band, both canopy tips and the full height of all three door pairs. Keep these inside the central square so a 350 by 310 px rounded mobile window can crop top and bottom. Extend the foreground paving naturally. Do not squash the building.

### H03 · Keng banner · `H03-panorama`

**16:9 · 3200×1800** · Namuna — H01.

> From the southwest forecourt look northeast at the south entrance with a level 32 mm lens. Anchor the portal near x=65%. Reserve the left third as quiet shaded stone facade and softly blurred tree shadow. Show the roofline against a pale clear sky and receding east bays. Preserve the true canopy shape.

### H04 · Kechki fasad · `H04-evening`

**16:9 · 3200×1800** · Namuna — H01.

> Photograph the same plaza at blue hour from 95 m south of the building, 28 mm corrected perspective. Include both ends of the facade and four distinct occupied levels. Warm 3000 K interior light, a thin light strip beneath the canopy and soft pools of light under the trees. Keep the sky cobalt with detail. Four small visitors, dry ground, no traffic streaks.

### H05 · Atriumning asosiy kadri · `H05-atrium`

**3:2 · 3000×2000** · Namuna — H01 va 6-bo‘lim.

> Place the camera just inside the central south entrance on level 1 looking due north, 1.6 m high, vertical-shift 24 mm. A continuous floor leads to the central atrium. Include the curved desk on the right, the olive tree to the left, escalators to either side, three upper gallery edges and a glimpse of the oval skylight. Soft noon skylight makes a luminous patch on terrazzo. Six small adults provide scale.

### H06 · Dron ko‘rinishi · `H06-aerial`

**16:9 · 3200×1800** · Namuna — H01, H04 va B01 tavsifi.

> Oblique aerial photograph from the southwest at 75 m altitude, 140 m horizontal distance, full 120 by 80 m roof visible. The long south front and shorter west side meet at the near corner. One oval rooflight centred over the atrium, service strip north, parking west, drop-off east, pedestrian forecourt south. Warm side light before dusk. Leave margin around the full site.

### H07 · Asosiy kirish · `H07-entrance`

**3:2 · 3000×2000** · Namuna — H01.

> Approach along the centre of the paved plaza from 14 m south, 35 mm eye-level lens. Show the three paired glass doors under the champagne canopy, a flush threshold, low contrast reflections, one adult holding a shopping bag at far left. Keep the direct path clearly visible.

### H08 · Mashina bilan kelish · `H08-arrival`

**3:2 · 3000×2000** · Namuna — H06 va H01.

> View southwest from the eastern drop-off at pedestrian eye level. A single unbranded silver car has stopped beside the kerb, a level walkway follows the east facade around to the south plaza. Use the canopy edge as a distant orientation cue. No invented road signs, no doorway at the drop-off.

### H09 · Ma’lumot stoli · `H09-info`

**3:2 · 3000×2000** · Namuna — H05.

> Ground-floor interior facing northeast from the entry passage. Focus on the low curved travertine desk with a recessed oak base, an attendant helping one adult visitor, a small screen turned away from camera. Preserve open circulation on the left and the eastern gallery behind. Natural 50 mm perspective.

### H10 · Lift va qulay yo‘lak · `H10-lift`

**3:2 · 3000×2000** · Namuna — H05.

> At the western lift lobby on level 1 look west from the main corridor. Two closed brushed champagne lift doors in ivory stone, a flush floor, a wide unobstructed approach, one adult wheelchair user approaching independently in a candid side view. Quiet diffuse light, respectful distance.

### H11 · Ikkinchi qavat galereyasi · `H11-gallery`

**16:9 · 3200×1800** · Namuna — H05.

> From the south edge of the level 2 gallery look northwest over the glass rail. Show a slice of the ground-floor tree below, two gallery edges above and warm storefronts across the void. Keep the void open, no floating bridges, no extra levels. A shopper passes in the foreground.

### H12 · Arxitektura detali · `H12-detail`

**4:5 · 2000×2500** · Namuna — H01.

> Photograph the junction of a limestone pier, a champagne fin and the curved underside of the south canopy with an 85 mm lens. Show subtle tool marks, a clean shadow gap and a faint plane-tree reflection. Fill the vertical frame with three material planes. No people.

## 4. Kategoriyalar, aksiyalar, ovqatlanish va video

C01–C06 uchun bir xil studiya tayyorlang. C01 chiqqach, qolgan beshta generatsiyada uni uslub namunasi qilib biriktiring. 1:1 kadr, iliq och kulrang fon, chap yuqoridan katta yumshoq yorug‘lik, tabiiy qisqa soya. Buyum kadr kengligining 60–70% ini egallasin. Har kartada bittadan aniq siluet. Mahsulotni boshqa kartaga ko‘chirmang.

### C01 · Erkaklar kiyimi · Tola 105 · `C01-men`

**1:1 · 2400×2400** · Namuna — studiya tavsifi.

> Make a clean retail category still life. A warm charcoal unstructured mens blazer on an invisible form, sleeves falling naturally, one notch lapel catching light, slightly turned to the right, visible wool weave. Centre it against warm light grey. Match the size and softness of the other category images.

### C02 · Ayollar kiyimi · Zarafshon 103 · `C02-women`

**1:1 · 2400×2400** · Namuna — C01 faqat yorug‘lik va fon uchun.

> Make a clean retail category still life. An ivory belted womens trench coat on an invisible form, one soft fold at the waist, clean collar, lightly textured cotton, front three-quarter view. Centre it against warm light grey. Match the size and softness of the other category images.

### C03 · Bolalar kiyimi · Kichkintoy 106 · `C03-kids`

**1:1 · 2400×2400** · Namuna — C01 faqat yorug‘lik va fon uchun.

> Make a clean retail category still life. A small sage-green knitted child-size cardigan laid flat, three natural wooden buttons and a ribbed collar, overhead view, no child or mannequin. Centre it against warm light grey. Match the size and softness of the other category images.

### C04 · Oyoq kiyim · Qadam 104 · `C04-shoes`

**1:1 · 2400×2400** · Namuna — C01 faqat yorug‘lik va fon uchun.

> Make a clean retail category still life. One unbranded bone-white leather low-top sneaker with a tan sole and slate suede heel, left-facing side profile, sole resting on the studio floor. Centre it against warm light grey. Match the size and softness of the other category images.

### C05 · Kosmetika · Ifor 102 · `C05-beauty`

**1:1 · 2400×2400** · Namuna — C01 faqat yorug‘lik va fon uchun.

> Make a clean retail category still life. A single frosted amber perfume flacon with a satin champagne cylinder cap, no label, a soft amber caustic on the ground and a clear glass edge. Centre it against warm light grey. Match the size and softness of the other category images.

### C06 · Aksessuarlar · Nafis 101 · `C06-bags`

**1:1 · 2400×2400** · Namuna — C01 faqat yorug‘lik va fon uchun.

> Make a clean retail category still life. A structured walnut leather shoulder bag, short arched handle, quiet brass fastening, soft real grain, three-quarter view, no monogram. Centre it against warm light grey. Match the size and softness of the other category images.

### A01 · Sovg‘alar haftaligi · Bolalar olami 201 · `A01-gifts`

**8:5 · 2400×1500** · Namuna — 04E bo‘lsa pushti sumka qismi.

> A small blush-pink gift handbag with a rounded handle and tiny matte flower charm, on a pale rose seamless sweep. Three tiny paper stars in muted gold, delicate soft shadow. Keep bag and handle inside the central 55% of the frame and upper left empty. No lettering or percentage.

### A02 · Qishki kolleksiya · Libos 202 · `A02-winter`

**8:5 · 2400×1500** · Namuna — 04E bo‘lsa qizil kurtka qismi.

> A single adult fashion model wearing a muted brick-red quilted winter jacket, dark neutral trousers and simple black glasses, natural movement at the collar, chest-up editorial crop on light blue-grey. Keep the head, hands and jacket inside the central square, breathing room over hair, quiet upper left.

### A03 · Krossovkalar · Qadam 104 · `A03-trainers`

**8:5 · 2400×1500** · Namuna — C04.

> Photograph the same bone-white and slate low-top, now as a pair placed diagonally on a matte desaturated navy surface. One shoe upright, the other tipped slightly to reveal the tan tread. A directional softbox reveals stitching. Keep both shoes in the centre 58%, upper left clear.

### A04 · Nonushta aksiyasi · Sadaf Café 301 · `A04-breakfast`

**8:5 · 2400×1500** · Namuna — D01.

> Reframe the D01 breakfast on the same warm oak table in soft morning sun. Place the cup and croissant together in the centre, leave an uncluttered upper left corner for a later badge. Preserve the cream ceramics and spoon. No hands.

### D01 · Qahvaxona · Sadaf Café 301 · `D01-cafe`

**1:1 · 2400×2400** · Namuna — H05 materiallari va ixtiyoriy 04E nonushta kadri.

> An overhead editorial photograph of one freshly baked croissant with toasted almond flakes on a warm ivory ceramic plate, cappuccino in a matching cup and saucer at upper right, one small steel spoon, oat napkin. Dappled morning light on an oak tabletop, believable crumbs, no extra place setting.

### D02 · Oilaviy restoran · Rayhon 302 · `D02-family`

**3:2 · 3000×2000** · Namuna — H05.

> Inside a level 3 family restaurant at lunchtime, a shared table set with a shallow platter of Uzbek plov, fresh achichuk salad and a small round loaf. Muted green upholstery and warm oak, a soft glimpse of the gallery outside, no staged crowd, natural window light, 45 mm lens.

### D03 · Kinobar · Kadr Bar 403 · `D03-cinema`

**3:2 · 3000×2000** · Namuna — H05.

> On level 4 photograph one plain ivory popcorn tub, a lidded drink and a brass-edged cinema counter against softly blurred dark burgundy acoustic panels. Warm practical lights, clear silhouettes and no movie posters, branded cups or text.

### D04 · Ovqatlanish hududi · 3-qavat · `D04-foodhall`

**16:9 · 3200×1800** · Namuna — H05 va D02.

> Wide 28 mm view from the south gallery of level 3 towards the northern dining fronts across the atrium. One upper gallery above. Show two or three small groups of adults at timber tables within dining premises, glass rail and a broad clear walkway. Soft afternoon light and restrained shop colours.

**Aksiya uchun demo matnlari** keyin saytda qo‘yiladi. A01 −25%, A02 −30%, A03 −40%, A04 soat 12:00 gacha −20%. Haqiqiy muddatlar belgilanmagan. Sarlavhalar va foizlarni generatsiya qilmang.

### V01 · Kechki dron videosi · 16:9 · 8 soniya

Avval H06 rakursini H04 yorug‘ligida statik kadr qilib tekshiring. Shu tasvirni video uchun boshlang‘ich kadr sifatida yuklang. Video vositasi bo‘lmasa shu kadrni poster sifatida saqlang.

> Generate a single stable 8-second blue-hour aerial shot of the approved Sadaf Mall. Start southwest of the building as in the reference. Over seconds 0–2 establish the whole south front and oval rooflight. During seconds 2–6 glide smoothly east along a shallow 12-degree arc at constant altitude and radius, tracking the central canopy. During seconds 6–8 ease to a gentle near stop. Keep facade bay count, roof, glazing, fin spacing, trees and surrounding streets fixed in three dimensions. Subtle natural adult pedestrian motion only. Warm interior light remains constant. No time lapse, no jump cut, no zoom, no morphing, no pulsating windows, no drone shadow. Silent, 24 fps if supported, 3840×2160 preferred, 1920×1080 acceptable.

### V02 · Mobil video · 9:16 · 6 soniya

> Using H02 for composition and H04 for illumination, shoot a continuous stabilised vertical approach to the same central entrance at dusk from pedestrian height. Advance 2 m over 6 seconds. Keep the door geometry and canopy inside the central safe area. Natural parallax between paving, planters and glass. One adult crosses near the edge, no faces close to camera. No cuts, captions, music or exposure flicker. Deliver a silent 1080×1920 clip and a matching still poster.

Saqlash — MP4 yoki vosita bergan asl video va shu ID bilan `-poster.jpg`. Har soniyadan bittadan kadrni solishtiring. Fasad o‘zgarsa harakatni yarmiga kamaytiring. Mijoz aytgan to‘liq aylanishni faqat to‘rtta tomoni tasdiqlangach sinang. Qisqa yoy noma’lum orqa fasadni uydirish xavfini kamaytiradi.

## 5. Ijarachilar reyestri va do‘kon suratlari

Quyidagi jadval barcha keyingi topshiriqlar uchun yagona ro‘yxat. Raqamning birinchi xonasi qavat. Masalan, 104 — 1-qavat, 04-joy. Har joy uchun `unit_id` = `u104`, demo ijarachisi uchun `store_id` = `s104`. Zona va ijarachi alohida saqlanadi. Kelajakda ijarachi almashsa, xona shakli saqlanadi. Bir necha joyni olgan obyekt bitta poligon.

| Joy | Do‘kon yoki xizmat | Kategoriya | 6-bo‘limdagi joy | Fasad va ichki kadr |
|---|---|---|---|---|
| 101 | Nafis | Sumka va aksessuar | 01 | S101 · I101 |
| 102 | Ifor | Atir va kosmetika | 02 | S102 · I102 |
| 103 | Zarafshon | Ayollar kiyimi | 03 | S103 · I103 |
| 104 | Qadam | Oyoq kiyim | 04 | S104 · I104 |
| 105 | Tola | Erkaklar kiyimi | 05 | S105 · I105 |
| 106 | Kichkintoy | Bolalar kiyimi | 06 | S106 · I106 |
| 107 | Vaqt | Soatlar | 07 | S107 · I107 |
| 108 | Nigoh | Optika | 08 | S108 · I108 |
| 109 | Ziyo | Kitoblar | 09 | S109 · I109 |
| 110 | Lola | Gullar | 10 | S110 · I110 |
| 201 | Bolalar olami | Sovg‘alar | 01 | S201 · I201 |
| 202 | Libos | Ustki kiyim | 02 | S202 · I202 |
| 203 | Atlas | To‘qimachilik | 03+04 | S203 · I203 |
| 205 | Marvarid | Zargarlik | 05 | S205 · I205 |
| 206 | Harakat | Sport | 06 | S206 · I206 |
| 207 | Makon | Uy jihozlari | 07+08 | S207 · I207 |
| 209 | Rang | Ijod buyumlari | 09 | S209 · I209 |
| 210 | Ohang | Audio | 10 | S210 · I210 |
| 301 | Sadaf Café | Qahvaxona | 01 | S301 · I301 |
| 302 | Rayhon | Oilaviy restoran | 02+03 | S302 · I302 |
| 304 | Don | Nonvoyxona | 04 | S304 · I304 |
| 305 | Barg | Choyxona | 05+06 | S305 · I305 |
| 307 | Meva | Sharbatlar | 07 | S307 · I307 |
| 308 | Muz | Muzqaymoq | 08 | S308 · I308 |
| 309 | Tandir | Milliy taomlar | 09+10 | S309 · I309 |
| 401 | Kadr | Kinoteatr | 01+02 | S401 · I401 |
| 403 | Kadr Bar | Kinobar | 03 | S403 · I403 |
| 404 | Bulut | O‘yin maydoni | 04+05+06 | S404 · I404 |
| 407 | Bosqich | Bouling | 07+08 | S407 · I407 |
| 409 | Ufq | O‘yin klubi | 09+10 | S409 · I409 |

### Do‘kon kadrlari qanday olinadi?

Har satr uchun quyida ikki mustaqil topshiriq berilgan. Ikkalasini ham 3:2, 2400×1600 o‘lchamida alohida yarating. **S** katalog va do‘kon kartasining birinchi rasmi, **I** galereyadagi ichki kadr. S uchun H05 va tegishli mahsulot namunasini, I uchun tayyor S kadrini ham biriktiring. Fayllar `S104-qadam-v01.jpg`, `I104-qadam-v01.jpg` kabi nomlansin. Har qavatning shimoliy joylari uchun kamera shimolga, janubiylari uchun janubga qaraydi. Katta do‘konlarda markaziy kirish qismini ko‘rsating. Xona raqamini suratga yozmang.

#### 101 · Nafis · Sumka va aksessuar · namuna C06

**S101** · From the public level 1 gallery face north towards the entrance of Nafis. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with walnut shelving and brushed brass hooks. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a walnut handbag on a stone plinth and neatly hung belts through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I101** · Step inside the same unit from S101. Use a 45 mm lens at chest height for a three-quarter view of a walnut handbag on a stone plinth and neatly hung belts. Continue the exact walnut shelving and brushed brass hooks from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 102 · Ifor · Atir va kosmetika · namuna C05

**S102** · From the public level 1 gallery face north towards the entrance of Ifor. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with frosted amber glass and matte ivory counters. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a perfume sampling island with amber flacons and paper strips through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I102** · Step inside the same unit from S102. Use a 45 mm lens at chest height for a three-quarter view of a perfume sampling island with amber flacons and paper strips. Continue the exact frosted amber glass and matte ivory counters from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 103 · Zarafshon · Ayollar kiyimi · namuna C02

**S103** · From the public level 1 gallery face north towards the entrance of Zarafshon. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with ivory drapery and champagne rails. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a belted trench coat and neutral cotton dresses on spaced hangers through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I103** · Step inside the same unit from S103. Use a 45 mm lens at chest height for a three-quarter view of a belted trench coat and neutral cotton dresses on spaced hangers. Continue the exact ivory drapery and champagne rails from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 104 · Qadam · Oyoq kiyim · namuna C04, A03

**S104** · From the public level 1 gallery face north towards the entrance of Qadam. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with slate-blue niches and pale oak benches. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal bone-white trainers with slate heels, a fitting bench and shoe wall through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I104** · Step inside the same unit from S104. Use a 45 mm lens at chest height for a three-quarter view of bone-white trainers with slate heels, a fitting bench and shoe wall. Continue the exact slate-blue niches and pale oak benches from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 105 · Tola · Erkaklar kiyimi · namuna C01

**S105** · From the public level 1 gallery face north towards the entrance of Tola. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with charcoal linen panels and dark oak. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a tailored charcoal blazer beside folded shirts through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I105** · Step inside the same unit from S105. Use a 45 mm lens at chest height for a three-quarter view of a tailored charcoal blazer beside folded shirts. Continue the exact charcoal linen panels and dark oak from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 106 · Kichkintoy · Bolalar kiyimi · namuna C03

**S106** · From the public level 1 gallery face north towards the entrance of Kichkintoy. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with soft sage arches and rounded birch fixtures. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a small knitted cardigan and low rails of pastel clothes through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I106** · Step inside the same unit from S106. Use a 45 mm lens at chest height for a three-quarter view of a small knitted cardigan and low rails of pastel clothes. Continue the exact soft sage arches and rounded birch fixtures from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 107 · Vaqt · Soatlar · namuna —

**S107** · From the public level 1 gallery face south towards the entrance of Vaqt. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with graphite portals and slim brass frames. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal minimal watches in softly lit glass cases through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I107** · Step inside the same unit from S107. Use a 45 mm lens at chest height for a three-quarter view of minimal watches in softly lit glass cases. Continue the exact graphite portals and slim brass frames from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 108 · Nigoh · Optika · namuna —

**S108** · From the public level 1 gallery face south towards the entrance of Nigoh. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with pale blue shelving and oak mirrors. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a fitting mirror beside neat rows of optical frames through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I108** · Step inside the same unit from S108. Use a 45 mm lens at chest height for a three-quarter view of a fitting mirror beside neat rows of optical frames. Continue the exact pale blue shelving and oak mirrors from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 109 · Ziyo · Kitoblar · namuna —

**S109** · From the public level 1 gallery face south towards the entrance of Ziyo. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with oak bookcases and a warm paper pendant. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a reading chair and stacks of books with spines turned away through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I109** · Step inside the same unit from S109. Use a 45 mm lens at chest height for a three-quarter view of a reading chair and stacks of books with spines turned away. Continue the exact oak bookcases and a warm paper pendant from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 110 · Lola · Gullar · namuna —

**S110** · From the public level 1 gallery face south towards the entrance of Lola. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with ribbed cream planters and botanical green accents. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a florist bench with tulips and kraft paper through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I110** · Step inside the same unit from S110. Use a 45 mm lens at chest height for a three-quarter view of a florist bench with tulips and kraft paper. Continue the exact ribbed cream planters and botanical green accents from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 201 · Bolalar olami · Sovg‘alar · namuna A01

**S201** · From the public level 2 gallery face north towards the entrance of Bolalar olami. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with dusty pink cubbies and cream shelving. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a blush handbag with a flower charm beside gift boxes through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I201** · Step inside the same unit from S201. Use a 45 mm lens at chest height for a three-quarter view of a blush handbag with a flower charm beside gift boxes. Continue the exact dusty pink cubbies and cream shelving from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 202 · Libos · Ustki kiyim · namuna A02

**S202** · From the public level 2 gallery face north towards the entrance of Libos. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with blue-grey plaster and black rails. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a brick-red quilted jacket and winter collection through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I202** · Step inside the same unit from S202. Use a 45 mm lens at chest height for a three-quarter view of a brick-red quilted jacket and winter collection. Continue the exact blue-grey plaster and black rails from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 203 · Atlas · To‘qimachilik · namuna —

**S203** · From the public level 2 gallery face north towards the entrance of Atlas. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with woven indigo panels and pale timber. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal fabric rolls and a cutting table with subtle local weave through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I203** · Step inside the same unit from S203. Use a 45 mm lens at chest height for a three-quarter view of fabric rolls and a cutting table with subtle local weave. Continue the exact woven indigo panels and pale timber from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 205 · Marvarid · Zargarlik · namuna —

**S205** · From the public level 2 gallery face north towards the entrance of Marvarid. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with warm champagne metal and pearl glass. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal small pearl pieces in low glass cases through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I205** · Step inside the same unit from S205. Use a 45 mm lens at chest height for a three-quarter view of small pearl pieces in low glass cases. Continue the exact warm champagne metal and pearl glass from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 206 · Harakat · Sport · namuna —

**S206** · From the public level 2 gallery face north towards the entrance of Harakat. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with graphite mesh and soft blue accents. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a display of yoga mats and fitness accessories through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I206** · Step inside the same unit from S206. Use a 45 mm lens at chest height for a three-quarter view of a display of yoga mats and fitness accessories. Continue the exact graphite mesh and soft blue accents from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 207 · Makon · Uy jihozlari · namuna —

**S207** · From the public level 2 gallery face south towards the entrance of Makon. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with natural ash and oatmeal curtains. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a staged living room with a textured rug and linen sofa through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I207** · Step inside the same unit from S207. Use a 45 mm lens at chest height for a three-quarter view of a staged living room with a textured rug and linen sofa. Continue the exact natural ash and oatmeal curtains from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 209 · Rang · Ijod buyumlari · namuna —

**S209** · From the public level 2 gallery face south towards the entrance of Rang. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with maple shelves with small colour accents. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal an orderly display of paint tubes and sketchbooks through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I209** · Step inside the same unit from S209. Use a 45 mm lens at chest height for a three-quarter view of an orderly display of paint tubes and sketchbooks. Continue the exact maple shelves with small colour accents from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 210 · Ohang · Audio · namuna —

**S210** · From the public level 2 gallery face south towards the entrance of Ohang. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with smoked glass and dark felt. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a headphone listening station and oak speaker cabinets through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I210** · Step inside the same unit from S210. Use a 45 mm lens at chest height for a three-quarter view of a headphone listening station and oak speaker cabinets. Continue the exact smoked glass and dark felt from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 301 · Sadaf Café · Qahvaxona · namuna D01

**S301** · From the public level 3 gallery face north towards the entrance of Sadaf Café. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with ivory tiles and an oak espresso bar. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal almond croissant, cream cappuccino cup and warm oak tables through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I301** · Step inside the same unit from S301. Use a 45 mm lens at chest height for a three-quarter view of almond croissant, cream cappuccino cup and warm oak tables. Continue the exact ivory tiles and an oak espresso bar from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 302 · Rayhon · Oilaviy restoran · namuna D02

**S302** · From the public level 3 gallery face north towards the entrance of Rayhon. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with muted green banquettes and oak screens. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a shared Uzbek lunch table under woven pendants through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I302** · Step inside the same unit from S302. Use a 45 mm lens at chest height for a three-quarter view of a shared Uzbek lunch table under woven pendants. Continue the exact muted green banquettes and oak screens from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 304 · Don · Nonvoyxona · namuna —

**S304** · From the public level 3 gallery face north towards the entrance of Don. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with warm terracotta tiles and pale wood. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal fresh round loaves behind a clear pastry case through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I304** · Step inside the same unit from S304. Use a 45 mm lens at chest height for a three-quarter view of fresh round loaves behind a clear pastry case. Continue the exact warm terracotta tiles and pale wood from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 305 · Barg · Choyxona · namuna —

**S305** · From the public level 3 gallery face north towards the entrance of Barg. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with olive linen and ribbed wood. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a ceramic tea service on an oak table beside cushioned seats through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I305** · Step inside the same unit from S305. Use a 45 mm lens at chest height for a three-quarter view of a ceramic tea service on an oak table beside cushioned seats. Continue the exact olive linen and ribbed wood from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 307 · Meva · Sharbatlar · namuna —

**S307** · From the public level 3 gallery face south towards the entrance of Meva. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with pale peach tile and brushed steel. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal citrus fruit baskets and a glass of fresh juice through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I307** · Step inside the same unit from S307. Use a 45 mm lens at chest height for a three-quarter view of citrus fruit baskets and a glass of fresh juice. Continue the exact pale peach tile and brushed steel from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 308 · Muz · Muzqaymoq · namuna —

**S308** · From the public level 3 gallery face south towards the entrance of Muz. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with pistachio tiles and cream counters. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a gelato case with a single cone in a holder through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I308** · Step inside the same unit from S308. Use a 45 mm lens at chest height for a three-quarter view of a gelato case with a single cone in a holder. Continue the exact pistachio tiles and cream counters from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 309 · Tandir · Milliy taomlar · namuna —

**S309** · From the public level 3 gallery face south towards the entrance of Tandir. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with sand plaster and deep terracotta accents. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a serving counter with hot flatbread and glazed bowls through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I309** · Step inside the same unit from S309. Use a 45 mm lens at chest height for a three-quarter view of a serving counter with hot flatbread and glazed bowls. Continue the exact sand plaster and deep terracotta accents from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 401 · Kadr · Kinoteatr · namuna D03

**S401** · From the public level 4 gallery face north towards the entrance of Kadr. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with deep burgundy acoustic walls and brass details. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal a small screening room with burgundy seats facing a blank screen through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I401** · Step inside the same unit from S401. Use a 45 mm lens at chest height for a three-quarter view of a small screening room with burgundy seats facing a blank screen. Continue the exact deep burgundy acoustic walls and brass details from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 403 · Kadr Bar · Kinobar · namuna D03

**S403** · From the public level 4 gallery face north towards the entrance of Kadr Bar. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with burgundy panels and brass counter edging. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal an ivory popcorn tub by the concession counter through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I403** · Step inside the same unit from S403. Use a 45 mm lens at chest height for a three-quarter view of an ivory popcorn tub by the concession counter. Continue the exact burgundy panels and brass counter edging from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 404 · Bulut · O‘yin maydoni · namuna —

**S404** · From the public level 4 gallery face north towards the entrance of Bulut. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with soft blue arches and padded sand-coloured walls. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal empty rounded soft play equipment and cushioned floor through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I404** · Step inside the same unit from S404. Use a 45 mm lens at chest height for a three-quarter view of empty rounded soft play equipment and cushioned floor. Continue the exact soft blue arches and padded sand-coloured walls from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 407 · Bosqich · Bouling · namuna —

**S407** · From the public level 4 gallery face south towards the entrance of Bosqich. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with maple strips and navy panels. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal short recreational bowling lanes with polished wood and balls through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I407** · Step inside the same unit from S407. Use a 45 mm lens at chest height for a three-quarter view of short recreational bowling lanes with polished wood and balls. Continue the exact maple strips and navy panels from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

#### 409 · Ufq · O‘yin klubi · namuna —

**S409** · From the public level 4 gallery face south towards the entrance of Ufq. Square-on 32 mm storefront photograph at 1.6 m, straight verticals. Frame the entrance with midnight blue felt and amber edge lighting. Keep the shared ivory mall surround and continuous terrazzo foreground. Reveal unbranded arcade cabinets viewed obliquely with abstract screens through clear glazing. Leave a blank fascia above the opening. Keep the door and main display in the central two thirds.

**I409** · Step inside the same unit from S409. Use a 45 mm lens at chest height for a three-quarter view of unbranded arcade cabinets viewed obliquely with abstract screens. Continue the exact midnight blue felt and amber edge lighting from the storefront. Show enough floor and background to explain the space. Natural material detail, subtle depth, no text, no duplicated props.

## 6. Bino va xarita uchun aniq geometriya

Bu bo‘limni chizma chizuvchi AI’ga 5-bo‘lim bilan birga bering. **Sonlar tasvirlardan ustun.** Suratga qarab yangi do‘kon qo‘shmang. Shimol tepada, sharq o‘ngda, janub pastda, g‘arb chapda. Ko‘cha va asosiy kirish janubda. L01 yer sathi. L00 yoki yerosti qavati yo‘q.

- Barcha M fayllar uchun `viewBox="0 0 1200 800"`. Boshlanish nuqtasi shimoli-g‘arbiy burchak. X sharqqa, Y janubga ortadi. 10 birlik = 1 shartli metr. Hech qaysi qavatni burmang, akslantirmang, siqmang.
- Fasad eni 120 m, chuqurligi 80 m. L01 balandlik belgisi 0 m, L02 +5 m, L03 +10 m, L04 +15 m, tom +20 m, parapet +21 m. Sayt xaritasida devor qalinligi va jihozlar soddalashtiriladi.
- To‘rtliklar `x1 y1 x2 y2` tarzida berilgan. Bu ikki qarama-qarshi burchak koordinatalari. Kenglik = x2−x1, balandlik = y2−y1. Misol uchun 104 poligoni `600,0 760,0 760,220 600,220`.
- Xona eshigi jamoat yo‘lagiga qaragan qirra o‘rtasida. Shimoliy do‘konlar uchun y=220, janubiylari uchun y=580. Eshik belgisini 24 birlik kenglikda chizing. Poligon yopiq qolsin. Birlashtirilgan joyda ichki chegara chizilmaydi.

| Joy | x1 y1 x2 y2 | Qaragan tomon |
|---|---|---|
| 01 | 120 0 280 220 | janub |
| 02 | 280 0 440 220 | janub |
| 03 | 440 0 600 220 | janub |
| 04 | 600 0 760 220 | janub |
| 05 | 760 0 920 220 | janub |
| 06 | 920 0 1080 220 | janub |
| 07 | 120 580 280 800 | shimol |
| 08 | 280 580 440 800 | shimol |
| 09 | 760 580 920 800 | shimol |
| 10 | 920 580 1080 800 | shimol |

### Barcha qavatda bir xil tayanchlar

Har koordinata ichki konturga nisbatan. Xizmat xonalari va vertikal transport do‘kon reyestriga kirmaydi. Dublikat ID bo‘lmasligi uchun har mahalliy ID oldiga qavat prefiksini qo‘ying, masalan `l02-lift-w`.

| Mahalliy ID | x1 y1 x2 y2 | Qoida |
|---|---|---|
| stair-w / stair-e | 0 0 120 220 / 1080 0 1200 220 | Ikki zina, yo‘lakka janubdan ochiladi |
| lift-w / lift-e | 0 340 100 460 / 1100 340 1200 460 | Ikkitadan liftli guruh, markazga ochiladi |
| wc-w / wc-e | 0 580 120 800 / 1080 580 1200 800 | Hojatxona va qulay kabina belgisi, kirish shimoldan |
| esc-w / esc-e | 220 365 390 435 / 810 365 980 435 | Har tomonda parallel ikkita eskalator, uzun o‘q sharq–g‘arb |
| atrium | 440 300 760 500 | L01 ochiq jamoat maydoni, L02–04 pol yo‘q, o‘tish taqiqlangan |
| lobby | 440 580 760 800 | L01 kirish vestibyuli, L02–04 oynali dam olish galereyasi |
| entry-s | x=480…720, y=800 | Faqat L01, janubiy portal. Eshik juftlari markazi x=540, 600, 660 |
| info | 670 615 730 650 | Faqat L01 ma’lumot stoli |
| tree | 458 522 486 550 | Faqat L01 zaytun tuvagi |

Qolgan ochiq yuzalar jamoat yo‘lagi. Y=260 va Y=550 bo‘ylab sharq–g‘arb yo‘nalishidagi o‘tishni saqlang. X=415 va X=785 bo‘ylab atrium yonidan o‘tish mumkin. Eskalator ustiga yo‘lak chizmang. L01 dan 2 ga, 2 dan 3 ga, 3 dan 4 ga va teskari o‘tishlar bor. L04 dan yuqoriga, L01 dan pastga belgi qo‘ymang. Bir xil tayanchlar qavatlar bo‘yicha ustma-ust tushadi.

### Chizma uslubi va fayl tuzilishi

1. Oq yo‘lak, savdo zonasi #E8E6E1, ovqatlanish #EEE2CF, ko‘ngilochar #DEE6EB, xizmat zonasi #E6E6E6, chiziq #494949, yozuv #151515. Bo‘shliq #F5F5F5 va diagonal shtrix. Kontur 2, ichki devor 1.5 birlik. Holatni rangdan tashqari raqam va shakl bilan ham farqlang.
2. Tekis ortogonal reja. Perspektiva, soya, dekorativ tekstura, 3D mebel, odamlar, reklamalar va tashqi fotosuratlar qo‘shilmaydi. Qavat nomi, shimol, masshtab, izohlar alohida ko‘rgazmali nusxada bo‘lsin. Interaktiv qatlamning viewBox qiymatini o‘zgartirmang.
3. SVG guruhlarining chizilish tartibi — `shell`, `circulation`, `voids`, `units`, `facilities`, `doors`, `labels`, `selection`. Guruh ID lariga ham qavat prefiksi qo‘shing. Har bir do‘kon uchun yagona yopiq polygon, tanlash uchun barqaror ID. Raqamlar alohida tahrirlanadigan text elementlarda. Yorliq va ikonlar uchun `pointer-events="none"`. Ijarachi nomi, kategoriya va tilni almashtirish keyin saytda bajariladi.
4. Masalan, M01 ichidagi Qadam elementi quyidagi ko‘rinishda bo‘ladi. To‘liq SVG ichida `xmlns="http://www.w3.org/2000/svg"` bo‘lsin.

```xml
<polygon id="u104" data-store-id="s104" data-floor="1"
  points="600,0 760,0 760,220 600,220" fill="#E8E6E1" stroke="#494949">
  <title>104 · Qadam</title>
</polygon>
```

5. Har M topshirig‘ida uchta fayl so‘rang. Masalan, `M01-L01.svg`, `M01-L01.csv`, `M01-L01.png` (2400×1600). PNG ko‘rib chiqish uchun. Asl SVG ichiga PNG joylamang. Tashqi font, tashqi manba, script yoki hodisa atributlari bo‘lmasin. SVG yoza olmaydigan modeldan faqat vizual eskiz oling. Uni interaktiv fayl deb belgilamang.
6. CSV uchun quyidagi tartibni saqlang. Har bir polygon uchun bitta satr. Vergulli qiymatlarni qo‘shtirnoqqa oling. `door_x,door_y` devordagi nuqta, `approach_x,approach_y` esa yo‘lakda, eshikdan 20 birlik narida. Xizmatlar alohida qatlamda.

```csv
floor,unit_id,store_id,name_uz,category_uz,x1,y1,x2,y2,door_x,door_y,approach_x,approach_y
1,u104,s104,Qadam,Oyoq kiyim,600,0,760,220,680,220,680,240
```

## 7. To‘rt qavat uchun alohida promptlar

Har topshiriqda 5–6-bo‘limni qo‘llang. Quyidagi satrlarda to‘liq hisoblangan geometriya berilgan. Jadvalni tekshirish uchun ham ishlating. Oxirgi ikki son eshik markazi.

### M01 · L01 · Kirish va savdo

> Produce M01-L01.svg, its CSV and a matching PNG proof. Use the exact 1200 by 800 coordinate system, common facilities and layer rules in section 6. Draw exactly 10 tenant polygons using the table below. Keep a solid, walkable atrium floor, three door pairs on the south threshold, the information desk and olive planter. Preserve a clear centre line from (600,800) to (600,400). The Qadam doorway must be at (680,220). Do not create extra tenants for absorbed bays. Keep the selection layer empty. Check every door and report mismatches.

| Joy | Nomi | x1 y1 x2 y2 | Eshik x y |
|---|---|---|---|
| 101 | Nafis | 120 0 280 220 | 200 220 |
| 102 | Ifor | 280 0 440 220 | 360 220 |
| 103 | Zarafshon | 440 0 600 220 | 520 220 |
| 104 | Qadam | 600 0 760 220 | 680 220 |
| 105 | Tola | 760 0 920 220 | 840 220 |
| 106 | Kichkintoy | 920 0 1080 220 | 1000 220 |
| 107 | Vaqt | 120 580 280 800 | 200 580 |
| 108 | Nigoh | 280 580 440 800 | 360 580 |
| 109 | Ziyo | 760 580 920 800 | 840 580 |
| 110 | Lola | 920 580 1080 800 | 1000 580 |

### M02 · L02 · Moda va sovg‘alar

> Produce M02-L02.svg, its CSV and a matching PNG proof. Use the exact 1200 by 800 coordinate system, common facilities and layer rules in section 6. Draw exactly 8 tenant polygons using the table below. Cut out the central void and guard all edges. The southern lobby is now a lounge. Atlas and Makon are each single merged polygons. Keep Bolalar olami and Libos distinct. Do not create extra tenants for absorbed bays. Keep the selection layer empty. Check every door and report mismatches.

| Joy | Nomi | x1 y1 x2 y2 | Eshik x y |
|---|---|---|---|
| 201 | Bolalar olami | 120 0 280 220 | 200 220 |
| 202 | Libos | 280 0 440 220 | 360 220 |
| 203 | Atlas | 440 0 760 220 | 600 220 |
| 205 | Marvarid | 760 0 920 220 | 840 220 |
| 206 | Harakat | 920 0 1080 220 | 1000 220 |
| 207 | Makon | 120 580 440 800 | 280 580 |
| 209 | Rang | 760 580 920 800 | 840 580 |
| 210 | Ohang | 920 580 1080 800 | 1000 580 |

### M03 · L03 · Ovqatlanish

> Produce M03-L03.svg, its CSV and a matching PNG proof. Use the exact 1200 by 800 coordinate system, common facilities and layer rules in section 6. Draw exactly 7 tenant polygons using the table below. Use the food colour for all seven units. Merge Rayhon, Barg and Tandir as specified. Sadaf Café is the northwest tenant immediately east of the west stair. Keep all dining furniture off the circulation layer. Do not create extra tenants for absorbed bays. Keep the selection layer empty. Check every door and report mismatches.

| Joy | Nomi | x1 y1 x2 y2 | Eshik x y |
|---|---|---|---|
| 301 | Sadaf Café | 120 0 280 220 | 200 220 |
| 302 | Rayhon | 280 0 600 220 | 440 220 |
| 304 | Don | 600 0 760 220 | 680 220 |
| 305 | Barg | 760 0 1080 220 | 920 220 |
| 307 | Meva | 120 580 280 800 | 200 580 |
| 308 | Muz | 280 580 440 800 | 360 580 |
| 309 | Tandir | 760 580 1080 800 | 920 580 |

### M04 · L04 · Kino va dam olish

> Produce M04-L04.svg, its CSV and a matching PNG proof. Use the exact 1200 by 800 coordinate system, common facilities and layer rules in section 6. Draw exactly 5 tenant polygons using the table below. Show one small cinema, a separate cinema bar, one play area, bowling and games. Only Kadr Bar uses the food colour. Keep unit 403 independently selectable. No escalator to an upper floor. Do not create extra tenants for absorbed bays. Keep the selection layer empty. Check every door and report mismatches.

| Joy | Nomi | x1 y1 x2 y2 | Eshik x y |
|---|---|---|---|
| 401 | Kadr | 120 0 440 220 | 280 220 |
| 403 | Kadr Bar | 440 0 600 220 | 520 220 |
| 404 | Bulut | 600 0 1080 220 | 840 220 |
| 407 | Bosqich | 120 580 440 800 | 280 580 |
| 409 | Ufq | 760 580 1080 800 | 920 580 |

## 8. Xarita nusxalari va qabul sinovlari

### P01 · Homepage xarita muqovasi · 3:2

> Duplicate M01 in a separate presentation file. Keep north up, the complete shell and all ten units. Hide tiny labels on this thumbnail, retain the entrance, lift and escalator symbols. Highlight only u104 in muted red #B62932 and place one white-centred pin at (680,110). Do not paint a route. Export P01-map.svg and a 1800×1200 PNG. Leave the original M01 untouched.

### P02 · Tanlangan do‘kon · to‘liq o‘lcham

> Create a second proof from M03. Highlight only u301 at (200,110). Retain every room number and facility. Use a dark outline and a pin in addition to the selected fill. Preserve the geometry of the central opening and show the approach from the public side at (200,240). No other store may appear selected. Output P02-cafe.svg and PNG.

### P03 · Qavatlarni solishtirish · 2400×1600

> Arrange the four equal-scale M drawings in a 2 by 2 proof sheet with a separate title strip above each plan. Use L01 and L02 on top, L03 and L04 below. Do not rotate. Label each plan with its level ID and count of tenants. Keep the sheet a derivative. Return the four source drawings independently.

### AI bajarishi kerak bo‘lgan tekshiruv

- [ ] XML ochiladi, barcha ID lar takrorlanmas, o‘lchamlar musbat va 1200×800 ichida. PNG ustiga bosiladigan soxta SVG yo‘q.
- [ ] L01 da 10, L02 da 8, L03 da 7, L04 da 5 ta joy. Jami 30. Birlashtirilgan joylarning eski ichki chiziqlari yo‘q. Har qavatdagi ijarachi zonalari yuzasi jami 352 000 kvadrat birlik.
- [ ] Hech bir do‘kon qo‘shnisining ichiga kirmaydi. Umumiy devorda tutashish mumkin. Hamma eshiklar ochiq yo‘lakka chiqadi. Yuqoridagi qavatlarda markaziy bo‘shliqdan yurib o‘tib bo‘lmaydi.
- [ ] SVG va CSV o‘zaro bir qiymatli. Har bir sNNN ga bitta uNNN mos. Har bir qavatni bir xil masshtabda ustma-ust ko‘rganda liftlar, eskalatorlar va zinapoyalar mos keladi.
- [ ] Sinov nuqtalari — L01 (680,110) Qadam, L02 (200,110) Bolalar olami, L02 (360,110) Libos, L03 (200,110) Sadaf Café, L04 (520,110) Kadr Bar. (600,400) hech bir qavatda do‘kon emas.
- [ ] 360 px enli ko‘rinishda kichik yozuvlar ustma-ust tushsa, poligonlarni o‘zgartirmang. Raqamlar va kattalashtirilgan alohida nusxani taklif qiling. Haqiqiy bosish, qidiruv va zoom sayt tayyor bo‘lganda sinaladi.
- [ ] Tekshirishni bajara olmasangiz “tekshirilmagan” deb yozing. Muammoli ID, kutilgan va olingan qiymatni ko‘rsating. Mos kelmagan chizmani yakuniy deb topshirmang.

## 9. Arxitektura albomi uchun chizmalar

Bular ijodiy taqdimot uchun qo‘shimcha manbalar. M01–M04 interaktiv xaritalarini alohida saqlang. B01–B07 uchun imkon bo‘lsa qatlamli SVG, vektor PDF va uzun tomoni kamida 3200 px PNG so‘rang. B08 uchun PNG yetadi. Har varaqda bitta asosiy chizma. Fon oq, tashqi kontur qalinroq, yordamchi chiziqlar kulrang. Faqat chizma raqami, o‘lchamlar, shimol belgisi va zarur daraja belgilari. Alohida tahrirlanadigan izohda “SADAF MALL · DEMO CONCEPT” yozuvi. Muhr, litsenziya, kadastr yoki tasdiq imzosi bo‘lmasin. Rasmdan matn aniq chiqmasa, yozuvsiz variant va alohida izoh faylini bering.

### B01 · Bosh reja

Namuna — H06, M01.

> Draw an orthographic north-up conceptual site plan in metres. Use a 200 m east-west by 160 m north-south site. From the northwest origin put the building at (40,30) to (160,110). South canopy x=88…112, y=110…114. Centre the public plaza and clear walk on x=100. Put oval tree planters at (80,125) and (120,125). Keep the west parking strip at x=5…35, service yard north of y=25, east drop-off at x=165…190 and the street along y=145…160. No geographic coordinates.

### B02 · Janubiy fasad

Namuna — H01, H04.

> Orthographic south elevation looking north, width 120 m. Six 8 m bays west, one 24 m central portal and six 8 m bays east. Portal spans x=48…72, height 10 m, three door pairs at x=54,60,66. Four levels at 0,5,10,15 m, roof 20 m, parapet 21 m. Render limestone joints and bronze fins as precise strokes. No perspective, no trees covering the elevation.

### B03 · Shimoliy fasad

Namuna — B01, B02.

> Draw the north service elevation looking south at the same scale as B02. Four storeys, 120 m width and 21 m parapet. Restrained pale stone, narrow upper glazing bands, two recessed service gates near the ends at ground level connected to service areas. No public portal, no retail glazing invented at the rear. East appears on the left.

### B04 · G‘arbiy fasad

Namuna — H06, B02.

> West elevation looking east. Draw 80 m depth with ten 8 m rhythm bays, four aligned levels and a 21 m parapet. South is on the right. Show only the profile of the projecting south canopy at the right edge. Emphasise vertical champagne fins, no public entrance on this face.

### B05 · Sharqiy fasad

Namuna — H08, B02.

> East elevation looking west, south on the left. Keep 80 m depth, ten 8 m bays, the same level markers and restrained stone piers. Show the south canopy projecting at the left edge. Show a fine ground line along the drop-off without signs or a new east entry.

### B06 · A–A bo‘ylama kesim

Namuna — M01–M04, H05.

> Cut west to east at plan y=400 looking north. Show the 120 m span, slabs at 0,5,10,15 m and roof at 20 m. Cut a continuous void from x=44 m to x=76 m in the three upper floors. Place the oval skylight section centred above it, 28 m across, rising to 23 m. Indicate west and east lift groups, escalator runs in their assigned footprints and guards beside the openings. Show only conceptual volumes, no structural sizing.

### B07 · B–B ko‘ndalang kesim

Namuna — M01–M04, B06.

> Cut along x=600 looking east. North on the left, south on the right. Show the 80 m depth. From the north show the shop depth 22 m, walk to 30 m, atrium from 30 to 50 m, walk to 58 m and south lobby to 80 m. Open the upper three slabs at the atrium. The glazed oval rooflight is 16 m across on this axis. Project the south canopy 4 m beyond the building. Match B06 level markers.

### B08 · Ajratilgan aksonometriya

Namuna — M01–M04, B06.

> Build a clean exploded axonometric from the four actual plans. Use one fixed orthographic view from the southwest, no vanishing points. Stack L01 lowest through L04 highest at equal diagrammatic intervals. Preserve the 3:2 footprint, upper openings and aligned cores. Use faint dashed projection guides. Float the roof with a single 28 by 16 m oval rooflight above the stack. Do not invent shops or use this image as the interactive map.

## 10. Natijani tuzatish uchun tayyor buyruqlar

Xatoni ko‘rsating va oxirgi to‘g‘ri namunani qayta biriktiring. Bir so‘rovda bitta nuqsonni tuzating. Faylni yangi versiya bilan saqlang.

**Binoning qiyofasi o‘zgarsa**

> Edit the latest shot using H01 as the architectural authority. Preserve the current camera position, crop, shadows and people. Restore the original three door pairs, single champagne canopy and ivory portal. Remove added towers and extra levels. Match only the bays visible from this camera. Return one corrected frame.

**Suratdagi uydirma yozuvlar**

> Retouch only the lettering, fake logos and sale labels. Replace them with the adjacent material, preserving grain, reflections, seams and shadows. Keep the blank sign panel. Do not change the product or remodel the background.

**Mobil kesimda asosiy obyekt yo‘qolsa**

> Recompose the approved source for the target crop. Extend only the surrounding background and give the subject more breathing room. Keep its original proportions. Place every essential detail inside the central 70% of the final window. Return the clean image without a crop guide.

**Interyer boshqa binoga o‘xshab qolsa**

> Treat H05 as the fixed interior. Keep the requested store display. Restore the gallery height, terrazzo scale, clear glass rail, oak trim and warm stone. Remove extra balconies, fountains and bridges. Keep the assigned floor and camera direction.

**Xarita raqami yoki zona xato bo‘lsa**

> Use section 7 as the geometry authority. Compare the SVG polygon and CSV row for [ID] against the listed corners and door point. Correct only that unit, its label, approach point and related selection. Keep all other coordinates and IDs unchanged. Return complete corrected files and a short before/after comparison. Recheck count, overlaps, unique IDs and total area.

**Fayl yaratish vositasi cheklangan bo‘lsa**

> Tell me which outputs you can actually deliver. Provide complete SVG and CSV text for a single requested floor if you can write structured text. For a photo-only tool return one image and skip structured files. Never rename a raster image to .svg or invent a download link.

## 11. Topshirish tartibi

Quyidagi papkalar yuborish uchun taklif. Hammasini to‘ldirish shart emas. Hozir tayyor bo‘lgan guruhni alohida ZIP qilib yuborish mumkin.

```text
sadaf-mall/
  references/    H01-facade-v02.jpg, H05-atrium-v01.jpg
  homepage/      H02, H03, C01…C06, P01
  about/         H04, H06…H12
  offers/        A01…A04
  dining/        D01…D04
  tenants/       104/S104-qadam-v01.jpg, 104/I104-qadam-v01.jpg
  maps/          M01-L01.svg, M01-L01.csv, M01-L01.png, M02…M04, P02, P03
  architecture/  B01…B08
  video/         V01, V02 va posterlar
  manifest.csv
```

**Qayd namunasi** — haqiqiy qiymatlarni yozing. Noma’lum parametrni bo‘sh qoldiring. Seed mavjud bo‘lsa qayd qiling. Bir xil seed turli modellar orasida aynan bir xil bino berishini kutmang.

```csv
id,file,version,status,reference,store_id,floor,model,seed,width,height,notes
H01,references/H01-facade-v02.jpg,2,selected,,,,,,,,south facade
S104,tenants/104/S104-qadam-v01.jpg,1,draft,H05+C04,s104,1,,,,,check shoes
```

**Oxirgi tekshiruv**

- [ ] Fasad, eshiklar, daraxtlar va soyabon H01 ga mos. Ichkarida qavatlar soni va galereya H05 ga mos.
- [ ] Kadrdagi odamlar, qo‘l, zinapoya, akslar, poyabzal jufti va idishlarda ko‘zga tashlanadigan buzilish yo‘q. Asosiy obyekt 160 px eskizda ham tushunarli.
- [ ] Desktop va mobil kesimlari ko‘rildi. Chegirma va matn uchun joy bor. Reklama matni suratga qo‘shilmagan.
- [ ] Tanlangan kadrlar asl sifatda saqlandi. Messenjer orqali yuborishda “fayl” yoki ZIP tanlandi. Batafsil tekshiruv uchun asl rasm ham bor.
- [ ] Har xarita SVG, CSV va preview bilan keladi. Yagona JPG bo‘lsa, uni “eskiz” deb belgilang va koordinata jadvalini saqlang.
- [ ] Har do‘kon faylining raqami reyestrga mos. Bir nechta variant bo‘lsa `selected` bilan bittasini ajrating. Tasdiqlangan nusxani ustidan yozmang.
- [ ] Qaysi AI ishlatilgani va tarqatish shartlari qayd etildi. Shaxsiy ma’lumot, maxfiy mijoz fayli va begona brend belgilari yo‘q.

**Birinchi yuborish uchun eng kichik to‘plam** — tanlangan H01, H02 va H05. Qolganlarini yaratishdan oldin shu uch kadrning 04E uslubiga mosligini tekshirish mumkin. Xarita uchun birinchi sinov sifatida M01 ning uch fayli yetadi.
