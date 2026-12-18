# ux-psychology (Claude Code plugin)

Growth.Design'ning 106 prinsipi va 52 case study'si asosida 3 ta skill:

| Skill | Qachon | Natija |
|---|---|---|
| `ux-review` | Mavjud ekran/oqimni tekshirish | 3–5 ta eng muhim muammo, har biriga tayyor tuzatish |
| `ux-copy` | UI matni yozish/yaxshilash | "Hozir → Yangi" jadvali |
| `ux-flows` | Yangi oqim loyihalash (onboarding, paywall, checkout...) | Qadamlar jadvali + o'lchov |

Umumiy bilim bazasi: `knowledge/` (core-rules, lessons, principles-106, case-studies).
`knowledge/case-studies/` — Growth.Design matni, mualliflik huquqi ularniki: ochiq ulashmang.

## O'rnatish
```
claude plugin marketplace add huzayfatokhtamurod/ux-psychology-skill
claude plugin install ux-psychology@ux-psychology-marketplace
```
Chaqirish: o'zi ishga tushadi yoki `/ux-psychology:ux-review`, `/ux-psychology:ux-copy`, `/ux-psychology:ux-flows`.

## O'zgartirish kiritish
Claude o'rnatilgan nusxani (`~/.claude/plugins/cache/...`) ishlatadi, bu papkani emas. O'zgarish ko'rinishi uchun:
1. Fayllarni tahrirlang.
2. `.claude-plugin/plugin.json` dagi `version` ni oshiring (masalan 2.1.0 → 2.1.1). Oshirilmasa, yangilanish kelmaydi.
3. Yuklang va yangilang:
```powershell
git add -A; git commit -m "update"; git push
claude plugin marketplace update ux-psychology-marketplace
claude plugin update ux-psychology@ux-psychology-marketplace
```
4. Claude'ni qayta ishga tushiring.

Yuklamasdan sinash: `claude --plugin-dir "$env:USERPROFILE\.claude\ux-psychology-plugin"`.

## O'xshash skillar bilan to'qnashuv
`design:ux-copy`, `ui-design-review:review` kabi skillar ham o'rnatilgan bo'lsa, Claude ulardan birini tanlab qolishi mumkin. Aniq shu plugin kerak bo'lsa, `/ux-psychology:...` bilan chaqiring.
