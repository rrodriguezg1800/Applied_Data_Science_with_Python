# Contributing

Thank you for helping make this learning hub more useful, accurate, and welcoming. By contributing, you agree to follow this guide and the [Code of Conduct](./CODE_OF_CONDUCT.md).

## Ways to contribute

- Report an incorrect explanation, broken cell, inaccessible instruction, or reproducibility issue.
- Improve clarity, accessibility, examples, or learning objectives.
- Add a focused exercise or a well-documented analysis that fits the learning roadmap.
- Review an open change and explain a concrete improvement.

## Before opening a change

1. Check existing issues and pull requests to avoid duplicating work.
2. Keep changes focused on a learning objective or documented problem.
3. Use material you created or have permission to share. Cite external datasets, code, figures, and methods close to where they are used.
4. Do not add credentials, personal information, restricted records, raw datasets, generated submissions, or third-party course handouts.
5. Explain data provenance, license, and any access restrictions for new data dependencies. Prefer small synthetic examples when possible.

## Notebook standards

- Use descriptive Markdown headings and explain the purpose of non-obvious steps.
- Keep code cells ordered and runnable from a clean kernel where dependencies and permitted input data are available.
- State required packages and expected local data paths.
- Use fixed random seeds when randomness affects the example.
- Check for accidental data leakage and distinguish training, validation, and test data.
- Explain the choice and limitations of metrics; do not present a score without context.
- Clear bulky outputs when they add no instructional value, but retain outputs that help readers understand a result.
- Avoid machine-specific paths, private cloud links, and unexplained external downloads.

## Validation

Before submitting, restart the notebook kernel and run the changed cells in order when the needed data and packages are available. If a full run is not possible, say why and provide the smallest useful validation (for example, syntax checks or tests on synthetic data).

## Pull requests

Include:

- the motivation and scope of the change;
- the learning objective or issue it addresses;
- how you validated the change; and
- attribution and license details for any external material.

Maintainers may request revisions or decline changes that are out of scope, cannot be redistributed, are not reproducible, or make unsupported claims.
