# ignore-scripts-guard

A lightweight npm/yarn package that acts as a guard to ensure lifecycle scripts are properly disabled in your repository.

## Why This Exists

This package is designed to **intentionally fail** during installation when npm/yarn lifecycle scripts are enabled. It serves as a safety mechanism for repositories that should never run dependency installation scripts for security or build consistency reasons.

## How It Works

When added as a dependency, this package will:
- Run `preinstall` and `postinstall` scripts that display an error message and exit with code 1
- **Block installation** if scripts are enabled
- **Allow installation silently** if scripts are properly disabled (scripts won't run at all)

This creates a fail-safe: if scripts are accidentally enabled, installation fails immediately with a clear error message explaining how to fix it.

## Installation

Add as a dev dependency:

```bash
npm install --save-dev ignore-scripts-guard
# or
yarn add -D ignore-scripts-guard
```

## Configuration

### Yarn Berry (v2+)

Add to your `.yarnrc.yml`:

```yaml
enableScripts: false
```

This prevents lifecycle scripts from third-party packages (including this guard).

### npm

Always install with:

```bash
npm install --ignore-scripts
```

### Yarn Classic (v1.x)

Always install with:

```bash
yarn install --ignore-scripts
```

## Use Cases

- **Security-sensitive repositories** - Prevent arbitrary code execution from dependencies
- **CI/CD pipelines** - Ensure consistent builds without dependency scripts
- **Development repositories** - Protect against accidental script execution during development

## Example Error

If scripts are enabled, you'll see:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ERROR: Installation scripts are enabled!

This package is designed to fail installation when lifecycle scripts are running.
It serves as a guard to ensure your repository has scripts properly disabled.

For Yarn Berry (v2+), add to .yarnrc.yml:
  enableScripts: false

For npm, use:
  npm install --ignore-scripts

For Yarn Classic (v1), use:
  yarn install --ignore-scripts
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## License

MIT
