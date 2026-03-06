## Code Style & Linting

Style is enforced by Roslyn analyzers and `dotnet format`.
Rules are defined in `.editorconfig` and `Directory.Build.props` at the repo root.
Read both files before writing any code.

### Build configuration
- `Nullable` is enabled — all code must be null-safe
- `TreatWarningsAsErrors` is enabled — warnings are build failures
- `EnforceCodeStyleInBuild` is enabled — style violations are build errors
- `Deterministic` is enabled — do not embed timestamps or dynamic values in assemblies

### Do not
- Run `dotnet format` yourself
- Add `#pragma warning disable` without an explanatory comment stating why
- Add `[SuppressMessage]` as a quick fix
- Fix a diagnostic by suppressing it — fix the root cause
- Embed build timestamps or environment-specific values in code

### When the build fails
- Paste the exact diagnostic code (e.g. CS8602) back into the prompt
- Fix the root cause, not the symptom
- If nullability cannot be resolved cleanly, ask before suppressing
