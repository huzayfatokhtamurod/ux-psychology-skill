# ux-psychology (Claude Code plugin)

Growth.Design UX psixologiyasi asosida 3 ta skill:

| Skill | Qachon | Natija |
|---|---|---|
| `ux-review` | Mavjud ekran/oqimni tekshirish | 3–5 ta eng muhim muammo, har biriga tayyor tuzatish |
| `ux-copy` | UI matni yozish/yaxshilash | "Hozir → Yangi" jadvali |
| `ux-design` | Yangi ekran yoki oqim (landing, forma, onboarding, paywall, checkout...) | Ekran/qadamlar jadvali + o'lchov |

Skillar uchun umumiy tartib (kontekst, bilimni o'qish, javob qoidalari): `knowledge/core-rules.md` boshida.

Umumiy bilim bazasi: `knowledge/` (core-rules, lessons, principles-106). Asl case study matnlari pluginga kirmaydi (mualliflik huquqi Growth.Design'niki); havola: `https://growth.design/case-studies/<slug>`.

## O'rnatish
```
claude plugin marketplace add huzayfatokhtamurod/ux-psychology-skill
claude plugin install ux-psychology@ux-psychology-marketplace
```
Chaqirish: o'zi ishga tushadi yoki `/ux-psychology:ux-review`, `/ux-psychology:ux-copy`, `/ux-psychology:ux-design`.

## O'zgartirish kiritish
Claude o'rnatilgan nusxani (`~/.claude/plugins/cache/...`) ishlatadi, bu papkani emas. O'zgarish ko'rinishi uchun:
1. Fayllarni tahrirlang.
2. `.claude-plugin/plugin.json` dagi `version` ni oshiring. Oshirilmasa, yangilanish kelmaydi.
3. Yuklang va yangilang:
```powershell
git add -A; git commit -m "update"; git push
claude plugin marketplace update ux-psychology-marketplace
claude plugin update ux-psychology@ux-psychology-marketplace
```
4. Claude'ni qayta ishga tushiring.

Yuklamasdan sinash: `claude --plugin-dir "$env:USERPROFILE\.claude\ux-psychology-plugin"`.
Boshqa plugin'ning o'xshash skilli tanlanib qolsa: `/ux-psychology:<skill>` bilan chaqiring.
