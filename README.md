# Vijay Pamu — Flutter Developer Portfolio

A responsive, creative dark-mode Flutter Web portfolio for Vijay Pamu. The visual direction uses expressive typography, electric-lavender and cyan accents, layered gradients, a code-inspired hero panel and interactive project cards. No profile photo is used.

## Featured projects

- **Podiem** — A movie community for discovering titles, sharing reviews and ratings, joining discussions and exploring creator profiles.
- **Housie** — A Tambola game with solo play, nearby-friend sessions and online rooms, including ticket-based winning patterns.
- **Card Game** — A multiplayer card experience with room-based online matches and offline computer opponents.
- **Inventory Pro** — A business tool for managing products, stock, orders and staff workflows, with progress updates and role-based access.
- **Money Minds** — A digital learning platform that organises educational video lessons, supports continued learning with cached content and provides content administration.
- **NutsBite** — An online store for dry fruits, berries, millets, seeds and spices, covering product discovery, cart, checkout and order fulfilment.

Descriptions are concise portfolio summaries, not copied source descriptions or disclosures of private implementation details.

## Run locally

```bash
flutter pub get
flutter run -d chrome
```

## Build for production

```bash
flutter build web --release
```

The production site is generated in `build/web`.

## Deploy to GitHub Pages

1. Push this project to a GitHub repository.
2. In repository **Settings → Pages**, select **GitHub Actions** as the source.
3. The included `.github/workflows/deploy.yml` builds and deploys the site on pushes to `main`.
4. The workflow uses the repository name as the base href for project Pages sites. For a custom domain/root deployment, change the build argument to `--base-href "/"`.

## Architecture

The codebase follows a pragmatic feature-first clean architecture:

```text
lib/
├── main.dart                     # App entry point
├── app.dart                      # Root PortfolioApp wiring theme, repository, and services
├── core/
│   ├── constants/                # Breakpoints, spacing, radii, and animation durations
│   ├── services/                 # LinkLauncher abstraction and UrlLauncherService
│   ├── theme/                    # Color tokens, typography helpers, and ThemeData
│   └── widgets/                  # Shared buttons, eyebrow labels, section wrapper, tag list
└── features/portfolio/
    ├── domain/
    │   ├── models/               # Immutable domain models and ProjectCategory enum
    │   └── repositories/         # PortfolioRepository contract
    ├── data/
    │   ├── portfolio_data.dart   # Editable static portfolio content and links
    │   └── static_portfolio_repository.dart
    └── presentation/
        ├── controllers/          # Scroll spy, progress tracking, and section navigation
        ├── pages/                # PortfolioHomePage scaffold
        └── widgets/              # Nav bar, hero, about, projects, experience, skills, contact, footer
```

## Personalise before publishing

Update `PortfolioData` in `lib/features/portfolio/data/portfolio_data.dart` with a verified LinkedIn URL, public email and hosted resume PDF URL. Inventory Pro and Money Minds currently have no public links configured. Verify all project URLs before publishing.

The portfolio intentionally does not invent contact details, project metrics or unverified claims.
