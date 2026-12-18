---
name: ux-flows
description: Designs or builds NEW UI with Growth.Design UX-psychology rules and dark-pattern checks — a single screen, landing page or form, or a multi-step flow (onboarding, signup, permission requests, paywall/trial, upgrade, checkout, cancellation, notification/retention) — returning screen content or a step-by-step flow, then implementing it if asked. Use when the user asks to make, build, design or plan new UI ("landing qil", "signup ekrani yasa", "onboarding loyihala"). For an existing screen use ux-review; for wording only use ux-copy.
---

# UX flows

Maqsad: shu mahsulot uchun yangi ekran yoki qadam-baqadam oqim, har ekran uchun aniq mazmun.

## 1. Kontekst
Loyihadan aniqlang (bo'lmasa ko'pi bilan 2 savol):
- Mahsulot, foydalanuvchi, uning asosiy vazifasi (job)
- Oqim maqsadi va o'lchov (activation, trial→to'lov, churn...)
- Cheklovlar: platforma (web/iOS/Android), mavjud ekranlar

## 2. Bilim
Yo'llar shu skill papkasiga nisbatan:
1. `../../knowledge/core-rules.md` — asosiy qoidalar va "Mavzu bo'yicha case'lar" ro'yxati.
2. Ro'yxatdan oqim mavzusiga mos **2–3 ta** case'ni `../../knowledge/lessons.md` da o'qing (Grep `### <slug>`).
3. Kerak bo'lsa asl matn: `../../knowledge/case-studies/<slug>.md`.

## 3. Loyihalash tamoyillari
- Avval qiymat (Aha-moment), keyin so'rov (signup, ruxsat, to'lov).
- Qadamlar soni minimal; har biri bitta maqsad, bitta asosiy harakat.
- Har so'rov kontekstli onda va sababi bilan.
- Chiqish/orqaga yo'l har qadamda; dark pattern yo'q.

## 4. Javob formati
Oddiy markdown'da yozing (kod blokiga o'ramang):

**Oqim:** nomi — maqsad: o'lchov

| # | Ekran | Asosiy matn / CTA | Nega shunday |
|---|---|---|---|
| 1 | ekran nomi | "sarlavha" / [tugma] | prinsip, 5–8 so'z |

**O'lchash:** 1–2 metrika va A/B test g'oyasi
**Xavf:** 1 jumla, bo'lsa

Ko'pi bilan 8 qadam. Bitta ekran so'ralsa — jadval o'rniga shu ekranning bo'limlari (yuqoridan pastga) va har biri uchun matn/CTA. Uzun nazariy izoh yo'q. Foydalanuvchi "qur" desa — oqimni kodda amalga oshiring.
