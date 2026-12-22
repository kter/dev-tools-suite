# Dev Tools Suite

A collection of developer utility tools built with Nuxt 3 and deployed on AWS.

## 🚀 Available Tools

- **Hash Generator** - Generate SHA-256, SHA-1, MD5, and SHA-512 hashes from text
- **QR Code Generator** - Generate QR codes from text, URLs, or any content with customizable options  
- **Unix Time Converter** - Convert between Unix timestamps and human-readable dates
- **Password Generator** - Generate secure passwords with customizable options
- **IP Calculator** - Calculate subnet masks, network addresses, and IP ranges
- **Markdown Preview** - Preview Markdown files with live rendering
- **String Converter** - Convert strings between various formats (Base64, URL encoding, etc.)
- **Code Diff** - Compare and visualize differences between text files
- **And many more...** - 21 tools total

## 🏗️ Architecture

- **Frontend**: Nuxt 3 (SPA mode) + TypeScript + Tailwind CSS
- **Infrastructure as Code**: AWS CDK (TypeScript)
- **Hosting**: S3 + CloudFront + Route53
- **CI/CD**: GitHub Actions with a per-tool deployment matrix
- **SSL Certificates**: AWS Certificate Manager

## 🛠️ Development

### Prerequisites

- Node.js 20+ (LTS)
- Bun 1.4.0
- AWS CLI configured with dev/prd profiles
- `mise` (`mise install` installs Node.js, Bun, and AWS CLI from `.mise.toml`)

### Local Development

```bash
# Install mise-managed tools
mise install

# Install root dependencies
bun install --frozen-lockfile

# Run hash-generator locally
cd tools/hash-generator
bun install --frozen-lockfile
bun run dev
```

### Deployment

#### Infrastructure (Manual)

Infrastructure should be deployed manually by administrators:

**AWS Infrastructure (CDK)**:
```bash
# Ensure mise-managed tools are installed
mise install

# Deploy AWS development environment
cd infrastructure/cdk
AWS_PROFILE=dev bun run cdk deploy DevToolsStack-dev -c environment=dev --require-approval never

# Deploy AWS production environment
AWS_PROFILE=prd bun run cdk deploy DevToolsStack-prd -c environment=prd --require-approval never
```

#### Applications (Automatic via GitHub Actions)

Applications are automatically deployed when changes are pushed:

- **Development**: Push to `develop` branch → deploys to dev environment
- **Production**: Push to `main` branch → deploys to production environment

The `deploy.yml` workflow handles:
- Change detection for each tool
- Matrix-based deployment
- Building and deploying to S3 buckets
- CloudFront cache invalidation
- Deployment status reporting

## 🌍 Environments

### Development Environment

- **Landing Page**: `https://dev.devtools.site`
- **Hash Generator**: `https://hash-generator.dev.devtools.site`
- **QR Generator**: `https://qr-generator.dev.devtools.site`
- **Password Generator**: `https://password-generator.dev.devtools.site`
- **All 21 tools**: `https://[tool-name].dev.devtools.site`

### Production Environment

- **Landing Page**: `https://devtools.site`
- **All 21 tools**: `https://[tool-name].devtools.site`

## 📁 Project Structure

```
dev-tools-suite/
├── tools/                       # All 21 developer tools
│   ├── landing-page/            # Main landing page
│   ├── hash-generator/          # Hash generator tool
│   ├── qr-generator/            # QR code generator tool
│   ├── unix-time-converter/     # Unix time converter tool
│   ├── password-generator/      # Password generator tool
│   ├── ip-calculator/           # IP subnet calculator
│   ├── markdown-preview/        # Markdown preview tool
│   ├── string-converter/        # String format converter
│   ├── code-diff/               # Text/code diff tool
│   └── [...17 more tools]       # Additional utility tools
├── infrastructure/
│   └── cdk/                     # AWS CDK Infrastructure (TypeScript)
├── tests/                       # Playwright E2E tests for all tools
├── .github/
│   └── workflows/
│       └── deploy.yml           # Deployment workflow
└── README.md
```

## 🧪 Testing

Each tool includes comprehensive Playwright E2E tests:

```bash
# Run tests for a specific tool
bun run playwright test tests/e2e/password-generator.spec.ts

# Run all tests
bun run test:e2e
```

## 🔧 Troubleshooting

### Common Issues

- **Frozen lockfile errors**: Run `bun install` in the affected package and commit its `bun.lock`
- **Platform-specific packages**: Root package.json is kept minimal to avoid platform conflicts

### Deployment Failures

- Verify AWS profiles are configured correctly (`dev`, `prd`)
- Check the GitHub Actions secrets and repository variables used by `deploy.yml`

For detailed troubleshooting steps, see `AGENTS.md` in the project root.
