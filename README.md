# action-repo

This repository is designed to trigger GitHub Webhooks that will be captured by the [webhook-repo](https://github.com/yourusername/webhook-repo).

## 🚀 Webhook Setup Instructions

1. **Navigate to Settings**: In this repository, go to **Settings** > **Webhooks**.
2. **Add Webhook**: Click the **Add webhook** button.
3. **Payload URL**: Enter your receiver's URL followed by `/webhook`.
   - Example: `http://your-server-ip:5000/webhook`
   - If testing locally, use a tool like [ngrok](https://ngrok.com/) to expose your local port 5000.
4. **Content Type**: Select `application/json`.
5. **Secret**: (Optional) Leave blank unless configured in your receiver.
6. **Trigger Events**: Select **Let me select individual events**:
   - [x] **Pushes**
   - [x] **Pull requests**
7. **Active**: Ensure the checkbox is checked.
8. **Save**: Click **Add webhook**.

## 🛠️ How to Trigger Actions

- **PUSH**: 
  - Edit any file (like this README) and commit changes directly to a branch.
  - Push a new commit from your local machine.
- **PULL_REQUEST**: 
  - Create a new branch: `git checkout -b feature-branch`.
  - Make a change and push: `git push origin feature-branch`.
  - Open a Pull Request on GitHub from `feature-branch` to `main`.
- **MERGE**: 
  - After opening a Pull Request, click **Merge pull request** and then **Confirm merge**.
