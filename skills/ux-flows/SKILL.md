---
name: ux-flows
description: Designs a new user flow (onboarding, signup, permission requests, paywall/trial, upgrade, checkout, cancellation, notifications/retention) for the user's product using UX-psychology rules and real case studies, returning a step-by-step flow with screen content. Use when the user asks to design, plan or build such a flow or feature, not to review an existing one.
---

# UX flows

Maqsad: shu mahsulot uchun qadam-baqadam oqim, har qadam uchun ekran mazmuni.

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
```
**Oqim:** <nomi> — maqsad: <o'lchov>

| # | Ekran | Asosiy matn / CTA | Nega shunday |
|---|---|---|---|
| 1 | ... | "..." / [..] | <prinsip, 5–8 so'z> |

**O'lchash:** <1–2 metrika va A/B test g'oyasi>
**Xavf:** <1 jumla, bo'lsa>
```
Ko'pi bilan 8 qadam. Uzun nazariy izoh yo'q. Foydalanuvchi "qur" desa — oqimni kodda amalga oshiring.
