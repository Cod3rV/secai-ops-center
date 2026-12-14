# SecAI+ Ops Center

Study app for CompTIA SecAI+ (CY0-001). One self-contained HTML file: no installs, no accounts, no outside requests.

**Live:** [https://cod3rv.github.io/secai-ops-center/](https://cod3rv.github.io/secai-ops-lab/#mission)

![Daily Mission in the Dusk sky](screenshots/mission-dusk.jpg)

## What's inside

| Area | What it does |
|---|---|
| Daily Mission | Spaced review across all four domains, sized Quick, Standard or Deep |
| 17 modules | Look-alikes, Name the Term, Rapid Quiz, Sort & Order for each module |
| Objective map | Every CY0-001 objective, the module that drills it, readiness by domain |
| Exam Lab | 60-question Exam Sim, Drill Down, Read Like CompTIA, PBQ Lab |
| AI Threat Lab | 42 animated scenarios in 8 sections: four learning types, neural networks, OWASP LLM Top 10, OWASP ML Top 10, threat modeling |
| Two skies | Dusk (deep emerald page, light cards) and Dawn (light), switched from the header |

| | |
|---|---|
| ![Modules in the Dawn sky](screenshots/modules-dawn.jpg) | ![Exam Lab in the Dusk sky](screenshots/exam-lab-dusk.jpg) |
| ![AI Threat Lab, LLM Top 10, in the Dawn sky](screenshots/threat-lab-dawn.jpg) | ![AI Threat Lab, threat modeling, in the Dusk sky](screenshots/threat-lab-dusk.jpg) |

## Run it

- **Online:** open the live link above.
- **Offline:** download `index.html` and open it in any current browser.

## Publish with GitHub Pages

1. Create a public repo named `secai-ops-center` and upload everything in this folder.
2. **Settings → Pages → Build and deployment:** Source *Deploy from a branch*, Branch `main`, folder `/ (root)`, then **Save**.
3. The site goes live at `https://cod3rv.github.io/secai-ops-center/` within a few minutes.

`.nojekyll` tells Pages to serve the files as they are. It's a hidden file, so if your computer hides it, the site still works without it.

## Privacy

Progress saves only in your own browser (`localStorage`, keys starting with `secai_`). The page loads no fonts, scripts, analytics or links from anywhere else.

## Disclaimer

Independent study aid. Not affiliated with, sponsored by or endorsed by CompTIA. CompTIA and SecAI+ are trademarks of CompTIA, Inc. All questions are original practice items, not exam content.

## License

All rights reserved. See [LICENSE](LICENSE).

Built by **Cod3rV**.
