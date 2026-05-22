# Monk Journal

**The calm, monk-aesthetic OS for the disciplined life** — focus (MonkMode), reflection (Journal), body (Nutrition + Workout), and goals in one mobile experience.

This GitHub organization hosts the product codebase. Most repositories are **private**; access is by invitation only.

---

## Repositories

| Repository | Role |
|------------|------|
| [**monk-journal-fe**](https://github.com/Monk-Journal/monk-journal-fe) | React Native (Expo) mobile app |
| [**monk_journal_be**](https://github.com/Monk-Journal/monk_journal_be) | Django REST API, Celery, Postgres |
| [**monk-pulse**](https://github.com/Monk-Journal/monk-pulse) | Internal ops dashboard (workflows, deps, deployment catalog) |
| [**monkjournal-landing**](https://github.com/Monk-Journal/monkjournal-landing) | Marketing / prelaunch site |

---

## Branch model

| Branch | Purpose |
|--------|---------|
| `dev` | Day-to-day integration (BE, FE, monk-pulse) |
| `stage` | Pre-production |
| `main` | Production releases |

Backend also uses `master` as the default trunk; treat `main` / `master` / `stage` / `dev` as protected once org rulesets are active.

---

## Environments (high level)

| Tier | Backend (Render) | Mobile |
|------|------------------|--------|
| **Dev** | `monk-journal-be-dev.onrender.com` | EAS dev profile |
| **Stage** | `api.stage.monkjournal.app` | EAS staging |
| **Prod** | `api.monkjournal.app` | App Store / Play |

---

## Contributing (team)

1. Open PRs into `dev` (or `main` for landing-only changes).
2. Do not force-push or delete trunk branches.
3. CI: `fe-ci` / `be-ci` on the respective repos — required checks on `main` / `stage` when branch protection is enabled.
4. Secrets and runbooks live in team ops docs (not in this public profile).

---

## Links

- **Organization:** [github.com/Monk-Journal](https://github.com/Monk-Journal)
- **Product site:** [monkjournal.app](https://monkjournal.app) *(when live)*

---

<sub>Organization profile README · [`Monk-Journal/.github`](https://github.com/Monk-Journal/.github)</sub>
