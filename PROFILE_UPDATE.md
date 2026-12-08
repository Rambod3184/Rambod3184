# Updating the GitHub profile

1. Edit the relevant details in `profile.json`.
2. Update the matching section content in `scripts/build_sections.py` when a visual panel needs changing.
3. Run:
   ```bash
   python build_profile.py
   python scripts/fix_alignment.py
   python scripts/build_sections.py
   ```
4. Commit and push the changed files to `Rambod3184/Rambod3184`.

The contribution snake is generated automatically by `.github/workflows/update-snake.yml`.
