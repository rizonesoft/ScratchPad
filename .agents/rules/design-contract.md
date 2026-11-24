---
trigger: always_on
---
# Design Contract Rule

## Contract
- Authoritative UI contract: `docs/design-contract.md` and golden baselines in `docs/assets/captures.md` and `resources/baseline/app/icon-window-chrome-evidence.png`.

## Tokens and icons
- Accent themes and WinUI 3 theme resources live in `src/Notepad.Core/AccentThemes.cs` and system theme resources (`theme-only` mode).
- Brand and titlebar icons live in `resources/brand/scratchpad-icon.svg` and `resources/titlebar-icon-32.png`.

## Never
- Never add raw `#RRGGBB` or `0xRRGGBB` or hardcoded `rgb()` or `ColorF` outside `src/Notepad.Core/AccentThemes.cs` and approved theme resources.
- Never add an inline unmanaged SVG, an emoji as an icon, or an unapproved backdrop.

## Static lint
- Run `python scripts/design-lint.py` (`theme-only` mode, `.conclave/design-lint.json`, enforced by `tools/githooks/pre-commit`).

## Rendered check
- Run `dotnet test --project tests/UI` (`tests/UI/GoldenComparisonTests.cs`) to compare built-app captures against baselines, and `pwsh tools/capture-readme.ps1` for README captures.
