# Ultimate UI/UX Guideline

A Codex skill for designing, building, reviewing, and refining web, mobile, and desktop interfaces. It combines visual direction, platform conventions, accessibility checks, and an offline design catalog in one workflow.

## Install in Codex

Clone this repository into your personal Codex skills directory:

```sh
git clone https://github.com/prp-e/ultimate-ui-ux-guideline-skill.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/ultimate-ui-ux-guideline"
```

Start a new Codex turn and invoke `$ultimate-ui-ux-guideline`. For example:

> Use $ultimate-ui-ux-guideline to design a responsive footwear storefront with a small collection and an accessible shopping bag.

> Use $ultimate-ui-ux-guideline to review this settings screen for keyboard navigation, error recovery, and small-screen layout.

## What it covers

| Task | Guidance |
| --- | --- |
| Set a visual direction | Build a layout, typography, and color system around the product and its audience. [Visual design](references/visual-design.md) |
| Design for a platform | Apply platform conventions for navigation, typography, controls, and motion. [Platform craft](references/platform-craft.md) |
| Review or refine an interface | Check hierarchy, responsive layout, accessibility, and interaction states. [Review and refinement](references/review-and-refinement.md) |
| Research a design system | Search palettes, type pairings, interaction guidance, and recommendations for a specific stack. [Design catalog](references/design-catalog.md) |

## Example built with the skill

[**After Hours**](examples/after-hours/index.html) is a responsive high-heels storefront with embedded product photography, size selection, and a browser-local shopping bag. After cloning the repository, open `examples/after-hours/index.html` in a browser. The demo uses HTML, vanilla JavaScript, and Tailwind via CDN. Products and prices are fictional, and the demo has no checkout.

### After Hours screenshots

| Desktop | Mobile |
| --- | --- |
| <img src="examples/after-hours/desktop.jpg" alt="Desktop storefront with a split hero and three products in a row" width="600"> | <img src="examples/after-hours/mobile.jpg" alt="Mobile storefront with the hero and products stacked vertically" width="195"> |

## Use the offline catalog directly

From the repository root, run either command with Python 3. The catalog requires no extra Python packages.

```sh
python3 catalog/scripts/search.py "luxury footwear boutique" --design-system -f markdown
python3 catalog/scripts/search.py "error summary validation" --domain ux
```

See [SKILL.md](SKILL.md) for the complete workflow.

## Credits

The workflow draws on Apple UI, [Impeccable](https://github.com/pbakaus/impeccable), [Anthropic Frontend Design](https://github.com/anthropics/skills/tree/main/skills/frontend-design), and [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill). The bundled UI/UX Pro Max catalog includes its [upstream license](catalog/LICENSE).
