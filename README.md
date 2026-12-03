<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/percona/peak-ui/main/.storybook/static/logo-peak-ui-dark.svg" />
  <img src="https://raw.githubusercontent.com/percona/peak-ui/main/.storybook/static/logo-peak-ui.svg" alt="Peak UI" height="37" />
</picture>

# Peak UI

> [!IMPORTANT]
> Peak UI has moved to the [PMM repository](https://github.com/percona/pmm/tree/main/ui/packages/peak-ui), at `ui/packages/peak-ui`, and this repository no longer gets updates.
>
> - **Changes:** open pull requests against [percona/pmm](https://github.com/percona/pmm), and report bugs in [PMM Jira](https://perconadev.atlassian.net/projects/PMM).
> - **Releases:** the npm name stays `@percona/peak-ui`. 1.0.33 is the last version from this repository; every PMM release now publishes it at the PMM version (`3.x.y`).
> - **Storybook:** the current catalog is on [Chromatic](https://main--6a31152ea29e3a78e1060595.chromatic.com/).

Peak UI (`@percona/peak-ui`) is Percona's React component library built on top of [MUI v7](https://mui.com/). It provides themed UI components, design tokens, and [react-hook-form](https://react-hook-form.com/)-integrated form inputs for Percona products, with theme variants, such as PMM (for Percona Monitoring and Management native UI).

Browse the components in [Storybook](https://percona.github.io/peak-ui/).

## Usage

Install the package and its peer dependencies (for date/time picker inputs, also install a date adapter such as `date-fns` and set up MUI X `LocalizationProvider`):

```bash
pnpm add @percona/peak-ui \
  react react-dom \
  @mui/material @mui/icons-material @mui/utils @mui/x-date-pickers \
  @emotion/react @emotion/styled \
  notistack react-hook-form
```

Wrap your app in `ThemeContextProvider` with one of the exported theme options (`baseThemeOptions`, `pmmThemeOptions`, or `sepThemeOptions`), then use the components:

```tsx
import { ThemeContextProvider, pmmThemeOptions, Card } from '@percona/peak-ui';

export const App = () => (
  <ThemeContextProvider themeOptions={pmmThemeOptions}>
    <Card>Hello, Percona</Card>
  </ThemeContextProvider>
);
```

Using an AI coding assistant? The package ships an [`AGENTS.md`](./AGENTS.md) with the usage rules agents need (theme wrapper, form binding, where Peak UI ends and MUI begins). It is readable straight from `node_modules/@percona/peak-ui/AGENTS.md`. Next to it, [`llms.txt`](./llms.txt) indexes every export with a one-line purpose and a link to its documentation.

## Development

Contributor conventions live in [`CONTRIBUTING.md`](./CONTRIBUTING.md).

```bash
pnpm install
```

| Task          | Command                              |
| ------------- | ------------------------------------ |
| Storybook dev | `pnpm storybook:dev` (port 6006)     |
| Build         | `pnpm build` (Rollup → `dist/`)      |
| Build (watch) | `pnpm build:watch`                   |
| Typecheck     | `pnpm typecheck`                     |
| Lint          | `pnpm lint`                          |
| Format check  | `pnpm format:check`                  |
| Tests         | `pnpm test`                          |

## Publishing

```bash
# 1. Bump the version in package.json (e.g. X.Y.Z)

# 2. Commit the change
git commit -am "release: vX.Y.Z"

# 3. Create an annotated tag
git tag -a vX.Y.Z -m "vX.Y.Z"

# 4. Push the commit and the tag
git push && git push --tags

# 5. Log in to npm (optional if already logged in; 2FA required)
npm login

# 6. Publish
pnpm publish --access public --registry https://registry.npmjs.org/
```
