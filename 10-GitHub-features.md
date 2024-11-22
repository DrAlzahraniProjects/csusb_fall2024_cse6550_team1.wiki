# GitHub Features Wiki Documentation

Welcome to the **GitHub Features**, a comprehensive guide designed to help you understand and effectively use 10 essential GitHub features. This documentation covers setup, usage, and best practices for maximizing your development workflow and project management capabilities.

## Table of Contents
1. [Codespaces](#codespaces)
2. [GitHub Pages](#github-pages)
3. [Wiki](#wiki)
4. [Copilot Chat](#copilot-chat)
5. [Copilot X](#copilot-x)
6. [GitHub Actions](#github-actions)
7. [GitHub Projects](#github-projects)
8. [GitHub Discussions](#github-discussions)
9. [Issue Tracking](#issue-tracking)
10. [Pull Requests](#pull-requests)

---

## Codespaces

### Installation
1. Navigate to your GitHub repository.
2. Click the **Code** button and select **Codespaces**.
3. Create a new Codespace on your desired branch.
4. Customize the environment using the `devcontainer.json` file for specific language or tool configurations.

![git](https://github.com/user-attachments/assets/e737651c-62bd-47b5-b28d-834b20140021)

### Configuration
1. Customize the environment by using a devcontainer.json file for specific languages or tools.
2. Use Docker containers to define dependencies and settings.

### Implementation
1. Launch a Codespace from GitHub or Visual Studio Code.
2. Set up and debug your project in the cloud.

### Usage
* Launch a cloud environment from GitHub or VS Code.
* Customize development environments using Docker containers.
* Collaborate in real-time with team members.

### Troubleshooting

* Verify Codespace availability under Settings > Codespaces.
* Ensure the devcontainer.json file is correctly formatted.


[Codespaces](https://github.com/codespaces)

---

## GitHub Pages

### Installation
1. Open your repository’s **Settings**.
2. Scroll to the **Pages** section.
3. Select the source branch and directory (default: `/docs` or the root).
4. GitHub automatically builds and hosts the site.
5. Optionally, configure a custom domain for your project.

### Configuration

* Verify the **Pages** section shows the deployment status as **Active**.  
* Enable **HTTPS** for a secure site (toggle **Enforce HTTPS**).  
* Add a theme using the **Theme Chooser** in the Pages settings.  
* Configure static site generators like **Jekyll** with a `_config.yml` file.

### Implementation

* Add HTML, Markdown, or static files to the selected branch/directory.  
* Create `index.html` or `README.md` to set the homepage.  
* Automate deployments using **GitHub Actions** workflows.  
* Test the site locally with Jekyll (`bundle exec jekyll serve`).   

### Usage
* Host project documentation, landing pages, or personal websites directly from your repository.
* Update content by committing changes to your repository.
* Use static site generators like Jekyll or Hugo for advanced theming.

### Troubleshooting

* Ensure the correct branch and directory are selected in Pages settings.  
* Check for missing `index.html` or `README.md` files in the configured directory.  
* Verify DNS settings for custom domains, including the `CNAME` file.  
* Review GitHub Actions logs for deployment errors if CI/CD is enabled.

[GitHub Pages Settings](https://github.com/settings/pages)

---

## Wiki

### Installation
1. Go to the **Wiki** tab in your repository.
2. Create a new Wiki page and structure your content using Markdown.

![Screenshot 2024-10-10 225818](https://github.com/user-attachments/assets/dbb5885a-aea9-43b9-a2d3-e93c49c67807)

3. Organize documentation into sections like SRS, architecture, and low-fidelity prototypes.

![srs1](https://github.com/user-attachments/assets/02476d57-5c41-4397-89d6-e63cd48e65a9)

![low](https://github.com/user-attachments/assets/1d2517ba-4d95-43b6-9b18-792a34c401ed)

![Screenshot 2024-11-22 001429](https://github.com/user-attachments/assets/f5f42146-358b-4701-ac6a-1dc292e51508)

[Visit Wiki Example](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki)

### Configuration

* Organize your Wiki into sections such as **SRS**, **Architecture**, and **Prototypes**.  
* Add a **Table of Contents** or navigation links for better usability.  
* Use screenshots and visuals to enhance clarity (e.g., SRS diagrams).  
* Customize the Wiki permissions for collaborators in **Settings**.  

### Implementation

* Draft project documentation, such as:  
   - **Roadmaps**  
   - **SRS (Software Requirements Specification)**  
   - **Design Specifications**  
* Use Markdown syntax for structured content.  
* Link related Wiki pages for seamless navigation.  
* Add meaningful images or diagrams to support your documentation.  

### Usage
- Document project roadmaps, SRS, and design specifications.
- Use navigation links between pages for seamless navigation.
- Update the Wiki regularly as your project evolves.

### Troubleshooting

* Ensure Wiki is enabled in repository **Settings**.  
* Verify proper Markdown formatting for consistent rendering.  
* Check broken links between pages and fix them.  
* Update outdated visuals, links, or content regularly to maintain relevance. 
---

## Copilot Chat

### Installation
1. Install the **GitHub Copilot** extension in Visual Studio Code.
2. Enable **Copilot Chat** under the extension settings.
3. Use the chat window in VS Code for real-time assistance.

![Screenshot 2024-10-14 124854](https://github.com/user-attachments/assets/87aea8b3-0376-40de-ac58-4250dd6bcfe6)

### Configuration

1. Open the **Settings** menu in Visual Studio Code.  
2. Navigate to the **Copilot Chat** section and enable it under the extension settings.  
3. Configure keybindings for quick access to Copilot Chat commands.  
4. Customize preferences like suggestions frequency, language-specific settings, or enabling telemetry.

### Implementation

1. Open a coding project in Visual Studio Code.  
2. Launch the **Copilot Chat** panel using the shortcut or the **View** menu.  
3. Use the chat interface to ask questions, such as:  
   - "Explain this code."  
   - "Suggest optimizations for this function."  
4. Get real-time debugging help, generate boilerplate code, or solve logic errors.

### Usage
- Ask coding-related questions in the Copilot Chat pane.
- Get real-time suggestions, explanations, or debugging help.
- Use commands like "explain this code" or "generate function" to speed up development.

### Troubleshooting

1. If Copilot Chat doesn’t work, verify that **GitHub Copilot** is properly installed and active.  
2. Ensure you’re signed in with the correct **GitHub account** with an active subscription.  
3. Check your internet connection and VS Code extension updates.  
4. Review the **Copilot Logs** for error messages by navigating to `Help > Toggle Developer Tools`.  

[GitHub Copilot Setup](https://github.com/copilot)

---

## Copilot X

### Installation
1. Enable **Copilot X** in your GitHub settings.

![Screenshot 2024-10-14 124215](https://github.com/user-attachments/assets/15951f0b-3714-404f-bff8-39f771c0c948)

2. Install the **GitHub Copilot** extension for Visual Studio Code.
3. Start typing in your editor, and Copilot X provides inline suggestions.

![Screenshot 2024-10-14 124150](https://github.com/user-attachments/assets/9c6f898c-e43e-4403-85ad-a65eca20e4cf)

### Configuration

1. Open Visual Studio Code and go to **Settings** > **Extensions** > **GitHub Copilot**.  
2. Enable **Copilot X** features like inline suggestions and advanced assistance.  
3. Configure specific language preferences or disable suggestions for certain file types.  
4. Test the integration by typing code in a supported language. 

### Implementation

1. Open a coding project in Visual Studio Code and start typing.  
2. Watch for inline suggestions provided by **Copilot X** in real-time.  
3. Use shortcuts like `Tab` to accept, or modify suggestions directly in your editor.  
4. Use Copilot X for advanced tasks like generating boilerplate code or optimizing logic.   

### Usage
- Accept or modify inline suggestions as you write code.
- Works seamlessly with multiple programming languages and frameworks.
- Boosts productivity and helps avoid syntax errors.

### Troubleshooting

1. If Copilot X doesn’t work, ensure it’s enabled in your **GitHub settings**.  
2. Check if you’re signed in to GitHub within Visual Studio Code.  
3. Verify your internet connection and update the **GitHub Copilot** extension.  
4. Review logs in Visual Studio Code under `Help > Toggle Developer Tools` for debugging errors.  

[GitHub Copilot X Settings](https://github.com/settings/copilot)

---

## GitHub Actions

### Installation
1. Create a `.github/workflows` directory in your repository.
2. Define workflows using YAML files.
3. Set triggers for workflows based on events like pushes or pull requests.

![Screenshot 2024-10-14 120917](https://github.com/user-attachments/assets/11e1222c-7fba-4869-85e8-8f750070d1bd)

### Configuration

1. Define workflows using YAML files inside the `.github/workflows` directory.  
2. Configure triggers like `push`, `pull_request`, or `schedule` to start workflows.  
3. Set up environment variables and secrets in your repository settings.  
4. Use reusable workflows or templates to standardize configurations across projects.  

### Implementation

1. Create a YAML file (e.g., `build.yml`) in the `.github/workflows` directory.  
2. Define jobs, steps, and actions to automate tasks such as testing or deployment.  
3. Use predefined actions from the GitHub Marketplace or write custom ones.  
4. Commit and push the changes to activate the workflow based on the defined triggers.

### Usage
- Automate tasks like testing, building, and deploying code.
- Integrate third-party actions from the GitHub Marketplace.
- View workflow results in the **Actions** tab.

### Troubleshooting

1. If a workflow fails, review the logs in the **Actions** tab for error details.  
2. Verify YAML syntax and ensure triggers and job definitions are correctly set.  
3. Check for missing or incorrectly configured environment variables or secrets.  
4. Use the `dry-run` feature to test workflows before executing them fully.  

[View Actions](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/actions)

---

## GitHub Projects

### Installation
1. Navigate to the **Projects** tab in your repository.
2. Create a new project board.

![Screenshot 2024-10-10 230845](https://github.com/user-attachments/assets/4ff99f23-1812-4b68-8d31-0c90f9c7fe74)

3. Add columns (e.g., To Do, In Progress, Done) and assign tasks to each column.

![Screenshot 2024-10-10 230829](https://github.com/user-attachments/assets/210da549-218a-40cb-8623-9be664890f6d)

### Configuration

1. Add columns such as **To Do**, **In Progress**, and **Done** to your board.  
2. Customize fields like status, priority, or assignee to suit your project needs.  
3. Use filters to organize and view specific tasks or milestones.  
4. Set up project permissions to control access for team members.  

### Implementation

1. Populate the board with tasks by creating or linking issues and pull requests.  
2. Assign tasks to team members and set due dates for milestones.  
3. Automate workflows using rules, such as moving tasks across columns based on status.  
4. Monitor progress with visual indicators and summary views.  

### Usage
- Use boards to track the status of tasks and milestones.
- Link issues or pull requests to project tasks.
- Automate task movement across columns based on status changes.

### Troubleshooting

1. If columns or tasks are missing, verify your project board configuration.  
2. Ensure issues or pull requests are linked correctly to project tasks.  
3. Check permissions if team members cannot access or update the board.  
4. Use GitHub’s help documentation or community forums for additional support. 

[View Projects](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/projects?query=is%3Aopen)

---

## GitHub Discussions

### Installtion
1. Go to the **Discussions** tab in your repository.
2. Enable Discussions if not already active.

![Screenshot 2024-10-10 231316](https://github.com/user-attachments/assets/691c312e-32c6-4f5d-b33c-4edc66c47cd2)

3. Create categories and organize discussions accordingly.

### Configuration

1. Customize categories to match your team's needs (e.g., Features, Support, etc.).  
2. Set category permissions (public or team-only) for better access control.  
3. Pin important discussions to highlight key topics.  
4. Enable moderation tools to manage spam or inappropriate content. 

### Implementation

1. Post discussions for brainstorming, announcements, or gathering feedback.  
2. Encourage team collaboration by tagging relevant contributors.  
3. Convert issues to discussions for topics that require community input.  
4. Link discussions to project boards, issues, or pull requests for better traceability.   

### Usage
- Start discussions and engage with team members or the community.
- Use it as a space for brainstorming, announcements, or Q&A.
- Structure discussions using categories.

### Troubleshooting

1. If the Discussions tab is missing, verify repository settings or permissions.  
2. Ensure proper category setup for better organization.  
3. If spam is an issue, enable moderation tools or restrict permissions.  
4. Refer to GitHub’s documentation or community forums for additional support.  

[Visit Discussions](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/discussions)

---

## Issue Tracking

### Installation
1. Navigate to the **Issues** tab in your repository.
2. Click **New Issue** to create a task.

![Screenshot 2024-10-10 221807](https://github.com/user-attachments/assets/024000ba-da9c-4f4c-860c-af409f7bc82b)

3. Use labels, milestones, and assignees for better management.

### Configuration

1. Set up **labels** (e.g., Bug, Enhancement, Help Wanted) for categorizing issues.  
2. Create **milestones** to group related issues by goals or deadlines.  
3. Assign team members to issues for accountability.  
4. Use templates to standardize issue creation, ensuring consistency. 

### Implementation

1. Document bugs, feature requests, or tasks as issues for clear tracking.  
2. Link issues to **pull requests** for better traceability of changes.  
3. Add comments and updates to issues to keep the team informed of progress.  
4. Use **close keywords** (e.g., `Fixes #issue_number`) in commits to resolve issues automatically.   

### Usage
- Track project progress with individual or grouped issues.
- Use templates to standardize issue creation.
- Link issues to pull requests or project boards for traceability.

### Troubleshooting

1. If the Issues tab is missing, ensure the repository is public or enable it in settings.  
2. Check permissions if contributors cannot create or comment on issues.  
3. For unorganized issues, review and refine labels or milestones.  
4. Refer to GitHub’s documentation for guidance on advanced issue management features. 

[View Issues](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/issues)

---

## Pull Requests

### Installation
1. Go to the **Pull Requests** tab in your repository.
2. Click **New Pull Request** and select the branch to merge from.

![Screenshot 2024-10-10 220351](https://github.com/user-attachments/assets/2a92dbae-2c11-4416-82dc-643dc67e68d9)

3. Review code and request approval from peers.

### Configuration

1. Configure **branch protection rules** to enforce code review before merging.  
2. Set up **status checks** (e.g., CI pipelines) to ensure successful tests before merging.  
3. Enable **merge options** to control how pull requests are merged (e.g., squash, rebase).  
4. Link related **issues** to the pull request for better traceability.  

### Implementation

1. Create a **new pull request** from your feature branch to the main branch.  
2. Review the changes, ensuring that the implementation aligns with project standards.  
3. Add a **descriptive title** and **clear description** to explain the purpose of the pull request.  
4. Request **peer reviews** to ensure code quality and identify potential issues.  

### Usage
- Use inline comments and suggestions for code review.
- Link pull requests to related issues or tasks.
- Ensure quality by running checks or tests before merging.

### Troubleshooting

1. If the pull request is not merging, ensure that there are no **merge conflicts**.  
2. If reviews are pending, **remind peers** to review and approve the changes.

[View Pull Requests](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/pulls)
