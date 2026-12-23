# Materiały — AI Startup Builders #2, Week 3 (MVP & vibe coding)

Komplet materiałów z mojego modułu na kursie Startup Builders #2 (czerwiec 2026). W1, W2 i W4 w tekście to tygodnie kursu: walidacja problemu, klient i pozycjonowanie, pierwsi użytkownicy i analityka. Wszystko do **czytania** w jednym miejscu. Tu **nie budujesz** — do buildu jest osobny szablon (niżej).

## Co tu jest

| Plik | Co to |
|---|---|
| **[PLAYBOOK.md](./PLAYBOOK.md)** | Pełny playbook 7-dniowego MVP: Fazy 0–5, anty-wzorce, realne czasy z pilotażu. Zacznij tutaj. |
| **[PODSUMOWANIE-W3.md](./PODSUMOWANIE-W3.md)** | Zapis z edycji kursu z czerwca 2026 na przykładzie ClearTable: co powstało, co się wysypało i jak to naprawić. Do poczytania po playbooku. |
| **[prompts/](./prompts)** | 4 prompty do wklejenia (Lovable / v0 / dowolny czat): `01-brand` → `02-prd` → `03-reguly` → `04-milestones`. Kolejność obowiązkowa. |
| **[slides/](./slides)** | Prezentacja ze Spotkania 1 (PDF + HTML, bez notatek mówcy). 👉 **otwórz w przeglądarce:** https://plipowczan.github.io/vb-w3-materials/slides/w3-spotkanie-1.html |

## 🛠️ Build — osobny szablon repo

Do budowy MVP używasz **szablonu build** (czysty scaffold + komendy):
👉 **https://github.com/plipowczan/vb-mvp-template** — klikasz *Use this template*.

- **Track Tech** (Claude Code): *Use this template*, komendy `/brand` `/prd` `/reguly` `/milestones` od razu działają.
- **Track Builder** (Lovable/v0): kopiujesz prompty z [`prompts/`](./prompts) tutaj do narzędzia. Szablon możesz użyć opcjonalnie jako magazyn kontekstu.

## 🔗 Narzędzia i materiały omawiane na spotkaniu

**Stack:**
- [Lovable](https://lovable.dev) · [v0](https://v0.dev) — Track Builder
- [Claude Code](https://claude.com/claude-code) — Track Tech
- [Supabase](https://supabase.com) (baza, gdy potrzebna) · [Vercel](https://vercel.com) (deploy)

**Skille / narzędzia agentowe:**
- **impeccable** — skill designowy, który tępi „AI-design tells" (Inter wszędzie, fioletowe gradienty, karty w kartach): [github.com/pbakaus/impeccable](https://github.com/pbakaus/impeccable). Instalacja: `npx impeccable skills install` lub `/plugin marketplace add pbakaus/impeccable`.
- **shared-skills** — skille `/ss:prd` i `/ss:prepare-goal` (Track Tech): [github.com/200iqlabs/shared-skills](https://github.com/200iqlabs/shared-skills).
- **OpenSpec / opsx** — spec-driven development, gdy projekt rośnie poza MVP: [github.com/Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec). Workflow `/opsx:*`.

## Kolejność pracy (skrót)

```
brand.md  →  prd.md  →  reguły projektu  →  milestones (goals.md)  →  build  →  deploy
   01          02            03                   04
```

Każdy krok konsumuje poprzedni. Pełny opis: [PLAYBOOK.md](./PLAYBOOK.md).

## Licencja

[MIT](./LICENSE). Możesz używać, zmieniać i rozwijać te materiały, także komercyjnie.
