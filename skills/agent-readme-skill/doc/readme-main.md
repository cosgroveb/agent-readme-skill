# README main guidance

The README is the repo entry point. It should get a new reader from project name to first useful run without turning into the manual.

## Recommended order

Start with this order, then delete anything the reader does not need:

1. Title and one-line description.
2. CI badge or other operational badge if it helps.
3. Demo image, GIF, or terminal transcript when it teaches faster than prose.
4. Safety warning or platform constraint when the user needs it before running commands.
5. Install.
6. Quick start.
7. Usage examples.
8. Configuration.
9. How it works or mental model.
10. Links to full docs, architecture discussion, API reference, or man pages.
11. Development.
12. License.

Skip sections that do not help the first reader.

## Installation

Put released install paths before source builds. If a project has Homebrew, Debian packages, npm, pip, or release artifacts, those belong near the top. Source builds belong in Development unless there is no released install path.

Do not present five equivalent branches in the quick start. Pick the common path, then add alternatives.

## Usage

Usage examples should be commands a real user might run. Prefer several short examples over one large scenario. Avoid dumping generated `--help` output into the README.

Good examples usually show:

- interactive run
- unattended or one-shot run
- resume or session path
- event log or transcript path
- provider or backend override, if the project supports one

## Mental model

Readers need a small model of how the tool behaves. They do not need implementation history.

Use the domain nouns that appear in the code and CLI, but avoid internal names that only maintainers know. Link architecture docs when the deeper mechanism matters.

## Development

Development sections are for people editing the repo. Include clone/build/test/check commands and links to contributor docs. Keep release, packaging, and generated artifact details out unless the maintainer needs them for ordinary work.

## License

Name the license from the license file and link it. License mistakes are credibility bugs.
