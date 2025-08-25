# Salesforce DX Project: Next Steps

Now that you’ve created a Salesforce DX project, what’s next? Here are some documentation resources to get you started.

# Salesforce DX Project

This is a Salesforce DX project structured with best practices for development, version control, and testing, using SFDX, Jest, and Prettier.

##  Project Structure

- **force-app/main/default/** – Contains Salesforce metadata (Apex classes, triggers, Lightning Web Components)
- **sfdx-project.json** – Configures package directories and project namespace
- **scripts/** – Custom automation or utility scripts (e.g., deployments, code formatting)
- **Husky & Prettier** – Pre-commit hooks and formatting rules for code consistency
- **Jest** – Salesforce LWC unit testing framework, configured via `jest.config.js`
- **.gitignore**, `.prettierignore`, `.forceignore` – Ensures sensitive or generated files are excluded

##  Features & Capabilities

- **Modular, source-driven development** via SFDX
- **Code consistency** enforced through Prettier formatting and Husky hooks
- **Automated testing** of Lightning Web Components using Jest
- **Optional scripting** for deployment or other developer conveniences

##  Tech Stack

- Salesforce DX (SFDX)
- Apex & Lightning Web Components (LWC)
- Jest for testing
- Prettier + Husky for code quality
- Node.js (for scripts and dev tooling)

##  Quick Start

###  Setup
1. Clone this repository:
   ```bash
   git clone https://github.com/vikrambagali/Salesforce.git
   cd Salesforce

## Deployment & Development

Authorize your Salesforce org:
```bash
sf org login web --alias myDevOrg
```
## Push metadata to your org:
```bash
sf project deploy start --target-org myDevOrg
```
## Code Formatting & Git Hooks

Format code manually:

```bash
npm run formate
```
# Husky enforces Prettier on every commit automatically.
## Running Tests (LWC)
```bash
npm test



