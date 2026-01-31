# Deno Azure Template

A starter template for deploying Deno applications to Azure Functions with GitHub Actions CI/CD.

## Overview

This template provides a minimal setup for building and deploying Deno-based serverless functions to Microsoft Azure. It includes pre-configured GitHub Actions workflows for automated deployments on push to the main branch.

## Features

- **Deno Runtime**: Modern, secure TypeScript/JavaScript runtime
- **Azure Functions Integration**: Serverless compute on Azure
- **Automated CI/CD**: GitHub Actions workflow for continuous deployment
- **TypeScript Support**: First-class TypeScript support via Deno

## Tech Stack

- [Deno](https://deno.land/) - A modern runtime for JavaScript and TypeScript
- [Azure Functions](https://azure.microsoft.com/en-us/services/functions/) - Serverless compute platform
- [GitHub Actions](https://github.com/features/actions) - CI/CD automation

## Project Structure

```
deno_azure_template/
├── .github/
│   └── workflow/
│       └── production.deploy.yaml  # GitHub Actions deployment workflow
├── deps.ts                         # Deno dependencies
├── index.ts                        # Main application entry point
└── LICENSE                         # MIT License
```

## Prerequisites

- [Deno](https://deno.land/#installation) installed locally
- An [Azure account](https://azure.microsoft.com/free/) with an active subscription
- An Azure Function App configured
- GitHub repository with access to GitHub Actions

## Setup

### 1. Clone the Repository

```bash
git clone https://github.com/dootbin/deno_azure_template.git
cd deno_azure_template
```

### 2. Configure Azure Function App

1. Create an Azure Function App in the [Azure Portal](https://portal.azure.com/)
2. Download the publish profile from your Function App
3. Add the publish profile as a GitHub secret named `AZURE_FUNCTIONAPP_PUBLISH_PROFILE`

### 3. Update Workflow Configuration

Edit `.github/workflow/production.deploy.yaml` and update:

```yaml
app-name: <Your_Function_App_Name>
package: <Path_to_your_Function_App_code>
```

Replace with your actual Azure Function App name and the path to your code.

### 4. Add Your Dependencies

Add your Deno dependencies to `deps.ts`:

```typescript
// Example
export { serve } from "https://deno.land/std@0.192.0/http/server.ts";
```

### 5. Implement Your Function

Write your serverless function logic in `index.ts`.

## Local Development

Run your Deno application locally:

```bash
deno run --allow-net index.ts
```

## Deployment

Deployments are triggered automatically when pushing to the `main` branch. The GitHub Actions workflow will:

1. Checkout the repository
2. Deploy the function to Azure using the configured publish profile

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
