### 🔄  (Optional) While developing you can copy the app folder to a running container for testing (provided there are no changes in dependencies)
`npx dhti-cli elixir dev -d ../dhti-elixir-template -n dhti-elixir-template -c dhti-langserve-1`

### 🔄 While developing you can copy the dist folder to a running container for testing
`npx dhti-cli conch dev -d ../openmrs-esm-dhti-template -n openmrs-esm-dhti-template -c dhti-frontend-1`

### 🔄 Copy a new bootstrap file to a running elixir for configuration
`npx dhti-cli docker bootstrap -f ~/bootstrap.py -c dhti-langserve-1`
