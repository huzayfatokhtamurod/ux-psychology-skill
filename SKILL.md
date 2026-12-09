---
name: ux-psychology
description: UX va xulq-atvor psixologiyasi qoidalari (Growth.Design: 106 prinsip + 52 case study). Ekran, oqim, onboarding, paywall/narx, checkout, bildirishnoma, ruxsat so'rash, bekor qilish, landing, forma, UI matni yaratish yoki tekshirishda, "UX tekshir", "bu ekran qanday", "konversiya/retention oshirish" so'ralganda ishlating.
---

# UX psixologiyasi qoidalari

Manba: Growth.Design. Avval shu fayldagi asosiy qoidalarni qo'llang. Chuqurroq kerak bo'lsa, quyidagi fayllarni oching (hammasini birdan o'qimang):

| Fayl | Nima bor |
|---|---|
| `references/lessons.md` | 52 case study'dan ~390 qoida va anti-pattern, case bo'yicha (`### <slug>`) — Grep bilan slug yoki prinsip nomini qidiring |
| `references/principles-106.md` | 106 kognitiv bias/prinsip: indeks (har biri qaysi case'larda uchrashi bilan) + 45 tasining ta'rifi, misoli, checklist'i |
| `case-studies/<slug>.md` | Asl case study to'liq matni (inglizcha) — faqat aniq dalil/raqam kerak bo'lsa |

## Qanday ishlatish

**Yaratishda:** vazifa mavzusini aniqlang → pastdagi "Mavzu bo'yicha case'lar"dan 2–4 tasini `lessons.md` ichida o'qing → qoidalarni dizayn/kod/matnga qo'llang.

**Tekshirishda (review):** natijani shu formatda bering, eng muhimi birinchi:
1. Muammo — qaysi joyda
2. Buzilgan prinsip (nomi) va nega foydalanuvchiga zarar
3. Aniq tuzatish
4. Dalil: case study slug'i (bo'lsa, raqam bilan)

Oxirida dark pattern bor-yo'qligini alohida ayting.

## Asosiy qoidalar (har doim)

### Qiymat va ketma-ketlik
5. **Avval qiymat, keyin so'rov.** Ro'yxatdan o'tish, ruxsat, to'lov, do'st taklif qilish — Aha-momentdan keyin (Reciprocity, Aha! moment).
6. Onboarding "qanday ishlatish"dan emas, "nima uchun kerak"dan boshlansin; tushuntirmang, ko'rsating.
7. Birinchi seansda foydalanuvchi kelgan asosiy vazifaga (job) olib boring; qolgan imkoniyatlarni keyin oching (Progressive Disclosure).
8. Katta so'rovni kichik qadamlarga bo'ling, birinchi qadam juda oson bo'lsin (Commitment & Consistency, Spark Effect).
9. Akkaunt yaratish va email tasdiqlashni imkon qadar kechiktiring (Deferred account creation); tasdiqlash ekranidan pochtaga to'g'ridan-to'g'ri havola bering (Sniper Link).

### Tanlov va diqqat
10. Variantlarni kamaytiring (3 tagacha), eng mosini oldindan tanlang yoki "eng mashhur" deb belgilang (Hick's Law, Default Bias, Social Proof).
11. Har ekranda bitta asosiy CTA; u katta, kontrastli, qo'l yetadigan joyda bo'lsin (Fitts's Law, Contrast).
12. Muhim narsani reklamaga o'xshatmang va reklama turadigan joyga (chet, banner) qo'ymang (Banner Blindness).
13. Bog'liq elementlarni guruhlang, ma'lumotni bo'laklang (Law of Proximity, Chunking). "Ko'zni qisish" testidan o'tkazing.
14. Defaultlar ongli tanlov: ko'pchilik ularni o'zgartirmaydi, shuning uchun foydalanuvchi manfaatiga qo'ying.
15. Signup va checkout sahifalarida ortiqcha navigatsiya havolalarini olib tashlang (Less Links, Less Leaks; +28%).
16. Bo'sh ekran qoldirmang: onboarding yoki bo'sh holatdan keyin birinchi aniq qadamni ko'rsating (Spark Effect).

### Matn
17. Aniq > aqlli. "Nima" emas, "nima uchun/nima foyda" deb yozing (Framing).
18. Ruxsat so'rovida aniq nima kelishini ayting; mavhum "foydali bildirishnomalar" emas.
19. Salbiy so'zlarni ijobiy ramkaga o'giring ("Past sifat" → "Trafik tejash").
20. Algoritm emas, odam nomidan gapiring; mavhum guruh emas, bitta aniq odam (Singularity Effect).
21. Uyaltiruvchi rad etish matni yo'q ("Yo'q, men pul tejashni yoqtirmayman") — confirmshaming.
22. Bitta narsaga bitta nom; ichki/texnik emas, tanish atamalar ("Pre-Payment" emas, "Savat") (Familiarity Bias).
23. Shaxsiy ma'lumot yoki biror harakat so'raganda sababini ayting — sabab bo'lsa, rozilik keskin oshadi.

### Kutish va fikr-mulohaza (AI mahsulotlar uchun ayniqsa muhim)
24. Kutish vaqtini bo'sh spinner bilan emas, nima bo'layotgani, keyingi qadam va foyda bilan to'ldiring (Chronoception).
25. Muhim natija juda tez chiqsa, ishonchsizlik tug'iladi — jarayonni ko'rsating (Labor Illusion). Lekin soxta progress yolg'on bo'lmasin.
26. Har harakatdan keyin nima bo'lganini ko'rsating; holatlar (mikrofon yoqiq, saqlandi) aniq ko'rinsin (Feedback Loop, Discoverability).
27. Har doim orqaga qaytish va chiqish yo'li ko'rinsin.
28. To'lov/upgrade/xariddan keyin natijani darhol tasdiqlang (balans, ochilgan imkoniyat) va foydalanuvchini asl maqsadiga qaytaring — aks holda "xato bo'ldi" deb support'ga yozadi.

### Personalizatsiya
29. Savol bersangiz, javobni natijada ko'rinadigan qilib ishlating ("javoblaringiz asosida"); yomon personalizatsiya yo'qligidan yomonroq.
30. Bilgan narsangizni qayta so'ramang (to'lovdan keyin ham).

### Ruxsat so'rash
31. Tizim dialogidan oldin o'z "yumshoq" so'rovingizni ko'rsating — tizim rad etilsa, qayta so'rab bo'lmaydi. Kontekstli onda so'rang (xabar yuborgandan keyin: 5x ko'proq rozilik) va aniq odam/foydani ayting.

### Motivatsiya va retention
32. Progress ko'rsating, tugallanmaganini ham (Goal Gradient, Zeigarnik).
33. Maqsad bajarilgach, tabiiy chiqish nuqtasi bering (Provide Exit Points).
34. Tajriba yakuni va cho'qqisini yaxshi qiling: to'lov, bekor qilish, vazifa tugashi ekrani (Peak-End Rule).
35. Bildirishnomalarni kam, foydalanuvchi qiziqishiga mos va xilma-xil yuboring; ko'p bo'lsa hammasini o'chiradi (Reactance, Habituation).
36. Qaytgan foydalanuvchiga yangi ekranlarni qalashtirmang — to'g'ri ishiga qaytaring.

### Narx, to'lov, bekor qilish
37. Narx, muddat, yangilanish sanasi, jarimalar — ochiq va bir joyda. "Oylik" deb yillik shartnoma yo'q.
38. Scarcity va taymerlar faqat haqiqiy cheklov bo'lsa.
39. Bekor qilish obuna bo'lish kabi oson bo'lsin; sabab so'rasangiz, javobni shu sababga moslang; oxirida aniq tasdiq bering.
40. Asossiz chegirma yog'dirmang — chegirma kutishga o'rgatadi.
41. Trial'da vaqt chizig'ini ko'rsating (bugun → eslatma → to'lov sanasi) va to'lovdan oldin eslatishni taklif qiling (Blinkist: +23% trial).

### Ishonch
42. Qancha shaxsiy ma'lumot so'rasangiz, shuncha shaffof bo'ling; muhim havolalarni mayda kulrang matnda yashirmang.
43. Tanish naqshlardan foydalaning (Familiarity Bias, Mental Model); yangi tushunchani tanish narsa orqali o'rgating.
44. "Eng mashhur", reyting, nishonlar faqat haqiqiy ma'lumotga tayansin; reklama kontentdan aniq ajralib tursin.
45. Grafik va raqamlar mutanosib va halol bo'lsin; kerakli kontekstni qo'shing, keraksiz vahima (qizil rang, faqat jami son) yaratmang (Negativity Bias).
46. Qarorning ikkinchi darajali oqibatini o'ylang: metrikani o'sishi foydalanuvchiga zarar keltirmaydimi (Second-Order Effect).

## Dark pattern ro'yxati (topilsa — albatta ayting)
Soxta taymer/kamyoblik · confirmshaming · yashirin to'lov · chalkash narx · qiyin bekor qilish (roach motel) · soxta personalizatsiya · oldindan belgilangan "tasodifiy" yutuq · qo'rqitish orqali ushlab qolish · reklama ko'paytirib premium sotish · bekor qilishni mayda havolaga yashirish.

## Mavzu bo'yicha case'lar (`lessons.md` dagi slug'lar)
- **Onboarding**: too-good-to-go-onboarding, trello-user-onboarding, hey-user-onboarding, headspace-user-onboarding, brave-browser-onboarding, blinkist-user-onboarding, 5-product-onboarding-mistakes-to-avoid, been-onboarding, mental-models, letterboxd-jobs-to-be-done, grammarly-onboarding-survey, loom-psychology
- **Paywall / narx / trial**: trial-paywall-challenge, adobe-trial-ux, mine-trial-conversion, tinder-monetization, strava-premium-preview, framing-effect, signal-revenue, audible-purchase-ux
- **Upgrade**: zapier-upgrade, mine-trial-conversion, grammarly-onboarding-survey, beehiiv-newsletter-subscription-ux, mcdonalds-self-serve-ux
- **Checkout**: godaddy-checkout-ux, amazon-purchase-ux, audible-purchase-ux, uber-eats-scarcity, mcdonalds-self-serve-ux, signal-revenue
- **Bekor qilish / offboarding**: adobe-cancel-subscription, typeform-offboarding, shortform-offboarding-quiz
- **Retention**: duolingo-user-retention, youtube-user-retention, clubhouse-user-retention, linkedin-retention-triggers, tiktok-feed-psychology, spotify-wrapped-psychology, zeigarnik-effect, instagram-monetization
- **Bildirishnoma**: amber-alert-ux, apple-sleep-notification, linkedin-retention-triggers, duolingo-user-retention, clubhouse-user-retention
- **Ruxsat so'rash**: hopper-permission-requests-ux, too-good-to-go-onboarding, 5-product-onboarding-mistakes-to-avoid, headspace-user-onboarding
- **Landing / reklama**: landing-page-ux-psychology, design-blunders, balance-psychology, social-proof, scarcity, hey-user-onboarding
- **Forma / signup**: sniper-link, trello-user-onboarding, tinder-monetization, landing-page-ux-psychology
- **So'rovnoma**: nps-surveys, typeform-offboarding, grammarly-onboarding-survey, letterboxd-jobs-to-be-done
- **AI / kutish / yuklanish**: labor-perception-bias, headspace-user-onboarding, brave-browser-onboarding
- **Dashboard / ma'lumot ko'rsatish**: coronavirus-dashboard-ux, spotify-wrapped-psychology, labor-perception-bias
- **Ishonch / maxfiylik / etika**: apple-privacy-policy, temu-onboarding-psychology, adobe-cancel-subscription, scarcity, social-proof
- **Jamoa jarayoni / qaror qabul qilish**: product-team-pitfalls, mental-models, letterboxd-jobs-to-be-done
