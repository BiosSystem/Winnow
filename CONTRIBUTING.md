
# Contributing to Winnow

First off, thank you for considering contributing to Winnow! It's people like you that make Winnow such a great tool.

## Where do I go from here?

If you've noticed a bug or have a feature request, make sure to check if there's an existing issue. If not, feel free to open a new one!

## Branching Strategy

- **`master`**: The main branch. Releases are tagged here, and all Pull Requests go to it. Do not commit directly to `master`.
- **`classic`**: A historical archive branch representing the original un-refactored fork.

## Pull Requests

1. Fork the repo and create your branch from `master`.
2. If you've added code that should be tested, add tests.
3. If you've changed APIs or features, update the documentation.
4. Ensure the script still works correctly (e.g. running `build.ps1` to bundle).
5. Ensure your code follows the existing style and conventions.
6. Open your Pull Request against the `master` branch.

## Code Style

Winnow uses standard PowerShell conventions. 
- Try to keep scripts modular by utilizing the `Scripts/` folder structure instead of adding everything into `Winnow.ps1`.
- UI changes should be made carefully inside `Schemas/`.

## Golden Rules

- **Identity**: Never include any AI signatures or bot references in commits or code comments. All code must appear human-authored.
- **Credit**: Maintain credits to the original upstream repository (Raphire/Win11Debloat) where applicable.

Thanks again for contributing!
