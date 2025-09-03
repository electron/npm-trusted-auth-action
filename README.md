# NPM OIDC Auth Action

A GitHub composite action that exchanges a GitHub Actions OIDC token for an npm registry auth token.

## Prerequisites

Your workflow must have the `id-token: write` permission to request OIDC tokens.

## Usage

```yaml
jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      id-token: write  # Required for OIDC token
    steps:
      - uses: actions/checkout@v4
      
      - uses: electron/npm-trusted-auth-action@v1
        with:
          package-name: '@your-scope/your-package'
      
      - name: Use npm token
        run: |
          # The NPM_TOKEN environment variable is automatically set
          npm publish --access public
```

## Inputs

| Name | Description | Required |
|------|-------------|----------|
| `package-name` | The npm package name to authenticate against | Yes |

## Outputs

| Name | Description |
|------|-------------|
| `npm-token` | The npm auth token (automatically masked as secret) |

## Environment Variables

After running, the action sets:
- `NPM_TOKEN`: The npm auth token for use in subsequent steps
