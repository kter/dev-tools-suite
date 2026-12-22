# Infrastructure

This directory contains the infrastructure as code for the DevTools Suite on AWS (CloudFront + S3, Route53).

## Directory Structure

```
infrastructure/
├── cdk/                    # AWS CDK (TypeScript)
│   ├── lib/
│   │   ├── certificate-stack.ts
│   │   ├── dev-tools-stack.ts           # Main AWS infrastructure
│   │   └── github-actions-stack.ts
│   └── bin/
│       └── deploy.ts
└── README.md              # This file
```

## Prerequisites

### For AWS (CDK)
- AWS CLI configured with appropriate profiles (`dev`, `prd`)
- `mise` (`mise install` installs Node.js, Bun, and AWS CLI from the repository `.mise.toml`)
- Node.js 20+

## Deployment

### AWS Infrastructure (CDK)

```bash
# Ensure mise-managed tools are installed
mise install

# Deploy to development
cd infrastructure/cdk
AWS_PROFILE=dev bun run cdk deploy DevToolsStack-dev -- -c environment=dev --require-approval never

# Deploy to production
cd infrastructure/cdk
AWS_PROFILE=prd bun run cdk deploy DevToolsStack-prd -- -c environment=prd --require-approval never
```

## Environment URLs

### Development Environment
- `*.dev.devtools.site`

### Production Environment
- `*.devtools.site`

## Monitoring and Health Checks

- CloudWatch alarms for AWS resources

## CI/CD Integration

Deployment runs through GitHub Actions: `.github/workflows/deploy.yml`

## Cost Optimization

- **AWS**: CloudFront edge locations, S3 storage classes

## Security

- **AWS**: IAM roles, CloudFront OAI, S3 bucket policies
- **DNS**: DNSSEC enabled on Route53 hosted zone

## Troubleshooting

### Common Issues

1. **DNS Propagation**: Route53 changes may take up to 5 minutes
2. **CDN Cache**: CloudFront caches content (TTL: 1 hour)

### Useful Commands

```bash
# Check AWS CloudFormation stacks
aws cloudformation list-stacks --region ap-northeast-1

# Test DNS resolution
dig devtools.site
nslookup poster-splitter.devtools.site
```

## Future Enhancements

1. **Geographic Routing**: Route traffic based on user location
2. **Edge Computing**: Implement serverless functions at edge locations
3. **Advanced Monitoring**: Centralized logging and metrics
