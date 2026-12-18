---
name: ux-review
description: Reviews an EXISTING screen, page, flow or UI code against Growth.Design UX-psychology rules and dark-pattern checks, returning the 3-5 changes that matter most for this product, each with a ready fix. Use when the user asks to check, review, audit or critique existing UI — layout, flow, onboarding, paywall, checkout, form ("UX tekshir", "bu ekran qanday", "nima yaxshilash kerak"). For wording only use ux-copy; for new UI use ux-flows.
---

# UX review

Maqsad: umumiy maslahat emas — **shu mahsulot, shu ekran** uchun eng ta'sirli 3–5 ta o'zgarish.

## 1. Kontekst (yozishdan oldin)
Loyiha fayllaridan (README, sahifa kodi, matnlar) yoki suhbatdan aniqlang:
- Mahsulot nima, kim ishlatadi
- Shu ekranning bitta maqsadi (foydalanuvchi uchun) va biznes maqsadi (signup, to'lov, retention...)
- Foydalanuvchi bu ekranga qayerdan keladi, keyin qayerga ketadi

Aniqlab bo'lmasa — **bitta** savol bering, keyin davom eting.

## 2. Bilim (faqat keraklisi)
Yo'llar shu skill papkasiga nisbatan:
- `../../knowledge/core-rules.md` — 42 asosiy qoida va mavzu → case ro'yxati. Har doim o'qing.
- `../../knowledge/lessons.md` — ekran mavzusiga mos 2–3 case bo'limini Grep bilan oching (`### <slug>`).
- `../../knowledge/principles-106.md`, `../../knowledge/case-studies/` — faqat aniq dalil kerak bo'lsa.

## 3. Saralash
- Faqat ekranda **haqiqatan bor** element bo'yicha topilma yozing. Har topilmada ekrandagi aniq narsani nomlang yoki iqtibos keltiring (tugma matni, komponent nomi, fayl:qator).
- "Umuman olganda...", "ko'rib chiqing", "ishonch hosil qiling" kabi umumiy gaplar taqiqlanadi.
- Ta'siri bo'yicha tartiblang: ekran maqsadiga eng ko'p xalaqit beradigani birinchi.
- Ko'pi bilan **5 ta**. Qolganini yozmang (so'ralsa beriladi).

## 4. Javob formati
Oddiy markdown'da yozing (kod blokiga o'ramang), shu tartibda:

- **Xulosa:** 1 jumla — ekranning eng katta muammosi.
- Raqamlangan 3–5 band, har biri:
  - qalin sarlavha: muammo va aniq element;
  - "Tuzatish:" — tayyor yechim (yangi matn, kod o'zgarishi yoki joylashuv);
  - kursivda "Nega:" — prinsip nomi va 5–10 so'z.
- Oxirgi qator: "Dark pattern: yo'q" yoki nomi va qayerda.
- Tuzatish **tayyor** bo'lsin: matn bo'lsa — yangi matnni yozing; kod bo'lsa — o'zgarishni ko'rsating.
- Case study nomi va statistika faqat foydalanuvchi so'rasa.
- Foydalanuvchi "tuzat" desa — o'zgarishlarni kodga o'zi kiriting.
