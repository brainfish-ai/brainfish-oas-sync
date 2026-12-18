# Brainfish OAS Sync GitHub Action

A GitHub Action to automatically sync OpenAPI Specification (OAS) files from your repository to your Brainfish API catalog. This action supports both YAML and JSON formats and automatically converts YAML files to JSON for upload.

## Features

- 🔄 **Auto-sync OAS files** to Brainfish catalog
- 📝 **YAML to JSON conversion** - automatically converts `.yaml` and `.yml` files to JSON
- 🔒 **Secure authentication** using a dedicated Brainfish OAS Sync token
- 📁 **Flexible file paths** - works with any OAS file location in your repo
- 🚀 **Easy integration** with GitHub workflows
- 📊 **Detailed logging** for debugging and monitoring

## Inputs

The following inputs are fully declared and documented in the [action.yml](action.yml):

### Required Inputs

- `brainfish_oas_sync_api_token` [**Required**] - Your Brainfish OAS Sync API token for authentication
- `oas_file_path` [**Required**] - Path to your OpenAPI Specification file (supports `.yaml`, `.yml`, `.json`)

### Optional Inputs

- `github_token` [**Optional**] - GitHub token (automatically provided, required only for private repositories)

## Outputs

- `status` - The status of the OAS sync operation
- `uploaded_file` - The name of the file that was uploaded to Brainfish

## Usage Examples

### Basic Usage - Sync on Push to Main

```yml
name: Sync OAS to Brainfish
on:
  push:
    branches: [main]
    paths: ['docs/api.yaml'] # Only run when OAS file changes

jobs:
  sync-oas:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        
      - name: Sync OAS to Brainfish
        uses: brainfish-ai/brainfish-oas-sync@v1
        with:
          brainfish_oas_sync_api_token: ${{ secrets.BRAINFISH_OAS_SYNC_API_TOKEN }}
          oas_file_path: 'docs/api.yaml'
```

### Sync on Release

```yml
name: Sync OAS on Release
on:
  release:
    types: [published]

jobs:
  sync-oas:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        
      - name: Sync OpenAPI Spec to Brainfish
        uses: brainfish-ai/brainfish-oas-sync@v1
        with:
          brainfish_oas_sync_api_token: ${{ secrets.BRAINFISH_OAS_SYNC_API_TOKEN }}
          oas_file_path: 'openapi.json'
```

### Multiple OAS Files

```yml
name: Sync Multiple OAS Files
on:
  workflow_dispatch: # Manual trigger

jobs:
  sync-multiple-oas:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        file:
          - 'docs/user-api.yaml'
          - 'docs/admin-api.yml'
          - 'docs/public-api.json'
    
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        
      - name: Sync ${{ matrix.file }} to Brainfish
        uses: brainfish-ai/brainfish-oas-sync@v1
        with:
          brainfish_oas_sync_api_token: ${{ secrets.BRAINFISH_OAS_SYNC_API_TOKEN }}
          oas_file_path: ${{ matrix.file }}
```

## Setup Instructions

### 1. Configure the OAS Sync Credential

Set `OAS_SYNC_API_TOKEN` in the Brainfish deployment and add the matching `BRAINFISH_OAS_SYNC_API_TOKEN` GitHub Actions secret. The endpoint selects its catalog from server configuration; the action does not accept or send a catalog ID.

### 2. Add Workflow File

Create `.github/workflows/sync-oas.yml` with one of the examples above.

## Supported File Formats

| Format | Extension | Conversion | Status |
|--------|-----------|------------|--------|
| YAML | `.yaml` | ✅ Auto-convert to JSON | ✅ Supported |
| YAML | `.yml` | ✅ Auto-convert to JSON | ✅ Supported |
| JSON | `.json` | ⚡ Upload as-is | ✅ Supported |

## Error Handling

The action provides detailed error messages for common issues:

- **File not found**: Check your `oas_file_path` parameter
- **Invalid YAML/JSON**: Validate your OAS file syntax
- **Authentication failed**: Verify `BRAINFISH_OAS_SYNC_API_TOKEN` matches the server's configured OAS sync credential
- **Catalog not found**: Verify the catalog configured for OAS sync exists
- **Network errors**: Temporary issues with Brainfish API

## Troubleshooting

### Common Issues

1. **"OAS file not found"**
   - Verify the file path is correct and the file exists
   - Use relative paths from the repository root

2. **"Authentication failed"**
   - Check that your OAS sync token matches the server configuration
   - Ensure the server has a valid catalog configured for OAS sync

3. **"Invalid YAML format"**
   - Validate your YAML syntax using a YAML validator
   - Check for proper indentation and structure

### Debug Mode

Enable debug logging by adding this to your workflow:

```yml
env:
  ACTIONS_STEP_DEBUG: true
```

## Development

### Building the Action

If you're contributing to this action or need to build it locally:

1. **Install dependencies**
   ```sh
   npm install
   ```

2. **Build the action**
   ```sh
   npm run build
   ```

3. **Test locally** (optional)
   ```sh
   # Create a test OAS file
   echo 'openapi: "3.0.0"' > test-api.yaml
   
   # Set environment variables
   export INPUT_BRAINFISH_OAS_SYNC_API_TOKEN="your-oas-sync-token"
   export INPUT_OAS_FILE_PATH="test-api.yaml"
   
   # Run the action
   node index.js
   ```

### Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run `npm run build` to update the `dist/` folder
5. Submit a pull request

## License

This project is licensed under the MIT License - see the repository for details.

## Support

- 📖 [Brainfish Documentation](https://help.brainfi.sh)
- 🐛 [Report Issues](https://github.com/brainfish-ai/brainfish-oas-sync/issues)
- 💬 [Community Support](https://github.com/brainfish-ai/brainfish-oas-sync/discussions)
