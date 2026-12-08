# Rambod Daraei — GitHub Profile

This repository contains the profile README and its generated SVG panels.

## Files

- `profile.json` — personal information shown in the profile.
- `portrait.txt` — RD ASCII monogram used because no personal photo was supplied.
- `templates/` — light and dark terminal-card templates.
- `dark.svg`, `light.svg` — generated profile header cards.
- `sections/` — six generated profile panels.
- `README.template.md`, `README.md` — profile README source and generated output.
- `scripts/build_sections.py` — generates the profile panels.
- `scripts/build_snake.py` — styles the contribution snake produced by GitHub Actions.
- `.github/workflows/update-snake.yml` — updates the contribution snake daily.

## Build locally

```bash
python -m pip install -r requirements.txt
python build_profile.py
python scripts/fix_alignment.py
python scripts/build_sections.py
```

Then commit and push the generated files to the `Rambod3184/Rambod3184` repository.

## Contribution snake

The GitHub Actions workflow generates contribution data for `Rambod3184` once per day and can also be run manually from the Actions tab. The first run may take a short time before the snake image appears.

## Updating your information

Edit `profile.json` for the main terminal card and `scripts/build_sections.py` for the illustrated panels. Then run the build commands above.

Only add work experience, proficiency ratings, education dates, or external profiles when those details have been confirmed.
