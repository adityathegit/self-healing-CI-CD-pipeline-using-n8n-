# AI-Powered Self-Healing CI/CD Pipeline (n8n + Groq + GitHub Actions)

An automated DevOps workflow that detects CI/CD build/test failures, analyzes error logs and changed files using **Groq AI (`openai/gpt-oss-120b`)**, generates a code fix, opens a Pull Request on GitHub, and notifies the team via Gmail.

## How It Works
1. **Failure Detection:** GitHub Actions runs tests on push. If a step fails, a webhook sends the repository, commit SHA, and run ID to **n8n**.
2. **Context Gathering:** n8n fetches the failed job logs, commit diff, and target source file via the GitHub REST API.
3. **AI Root-Cause Analysis:** A Groq LLM node inspects the failure logs and source code to generate a valid JSON fix (`branch_name`, `file_path`, `fixed_code`, `pr_title`, and `pr_body`).
4. **Automated Remediation:** n8n creates a new `ai-fix/*` branch, commits the patched file, and opens a Pull Request against `main`.
5. **Notification:** Sends a formatted HTML summary email via Gmail with the root cause and PR details.

## Setup Instructions

### 1. Import n8n Workflow
1. Open n8n and import `n8n/self-healing-workflow.json`.
2. Configure the 4 required credentials in n8n:
   - **Header Auth (`N8N_WEBHOOK_SECRET`):** Used to authenticate incoming GitHub webhook requests.
   - **Bearer Auth (`GITHUB PAT`):** GitHub Personal Access Token with `repo` and `workflow` scopes.
   - **Groq API:** Your Groq API key.
   - **Gmail OAuth2:** Connected Gmail account for notifications (update the `sendTo` email address in the Gmail node).
3. Activate the workflow and copy the **Production Webhook URL**.

### 2. Configure GitHub Secrets
In your GitHub repository, go to **Settings > Secrets and variables > Actions** and add:
- `N8N_WEBHOOK_URL`: Your active n8n webhook URL.
- `N8N_WEBHOOK_SECRET`: The secret token configured in your n8n Header Auth credential.
