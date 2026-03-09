# ts7-issue-reproduction

This repo reproduces an issue with tsgo and the VS Code TypeScript Native Preview extension.

This occurs when the JS codebase is in a subdirectory of the repo, rather than the main directory.

Open this repo with the TS Native VS Code extension and see that the tsgo status bar item is yellow, with no clear warning or error message that I can find. It doesn't appear to be fixed by passing a tsdk value either?

Instructions:

- `git clone https://github.com/connorshea/ts7-issue-reproduction.git`
- `cd ts7-issue-reproduction/client`
- `pnpm install`
- `cd ..`
- `code .`
- Open `client/src/index.ts` and see that the tsgo status bar item is yellow.

This happens - as far as I can tell - regardless of setting any `typescript.native-preview.tsdk` value in `.vscode/settings.json`. The extension seems to be unable to find the tsgo binary, even when the path is correct.
