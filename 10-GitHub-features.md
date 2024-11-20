This Wiki provides a detailed overview of 10 essential GitHub features, including setup, usage, and best practices for each. Use this guide to maximize your development workflow and project management.

## Codespace

### Setup
1. Navigate to your GitHub repository.
1. Click on the Code button, then select Codespaces.
1. Create a New Codespace on the branch you want to work on.
1. Customize your environment using the devcontainer.json file for specific language or tool configurations.

![git](https://github.com/user-attachments/assets/e737651c-62bd-47b5-b28d-834b20140021)

### Usage
* Launch a cloud environment from GitHub or VS Code.
* Customize your development environment with Docker containers.
* Work in collaborative environments with team members.

## Pages

GitHub Pages is a static site hosting service designed to host project documentation, landing pages, or personal websites. It’s often used for showcasing project documentation and has integration with GitHub repositories for automatic deployments.

### Setup
1. Go to the repository’s Settings.
1. Scroll down to the Pages section.
1. Select the source branch and directory (default is /docs or the root).
1. GitHub will automatically build and host the site.
1. Optionally, configure a custom domain for your project.
### Usage
* Host your project’s documentation or website directly from your repository.
* Update content by committing changes to your GitHub repository.
* Integrate with static site generators like Jekyll or Hugo for advanced theming.

## Wiki

The Wiki feature is used for documenting project-related information like Software Requirement Specifications (SRS), architecture design, and prototypes. It serves as a collaborative tool to provide clear, structured documentation.

### Setup
1. Go to the Wiki tab in your repository.
1. Create a new Wiki page and structure your content using Markdown.
![Screenshot 2024-10-10 225818](https://github.com/user-attachments/assets/dbb5885a-aea9-43b9-a2d3-e93c49c67807)

1. Organize the documentation into sections such as SRS, architecture, and low-fidelity prototypes.

![srs1](https://github.com/user-attachments/assets/02476d57-5c41-4397-89d6-e63cd48e65a9)

![low](https://github.com/user-attachments/assets/1d2517ba-4d95-43b6-9b18-792a34c401ed)

![Screenshot 2024-10-23 212240](https://github.com/user-attachments/assets/68916e87-2e3f-4fcb-aa6b-3985bd9c400f)



            https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/wiki

### Usage
* Create a detailed project roadmap, SRS, and design documents.
* Link between pages for easy navigation.
Update documentation regularly as the project evolves.

## Copilot Chat

Copilot Chat provides real-time coding assistance through an interactive chat window. Developers can ask coding questions, get code snippets, or debug issues interactively within their IDE.

### Setup
1. Install the GitHub Copilot extension in Visual Studio Code.
1. Enable Copilot Chat under the extension settings.
1. Use the chat window to interact with Copilot.

![Screenshot 2024-10-14 124854](https://github.com/user-attachments/assets/87aea8b3-0376-40de-ac58-4250dd6bcfe6)

### Usage
* Ask questions directly in the Copilot Chat pane.
* Get real-time coding suggestions, explanations, or debugging help.
* Use commands like "explain this code" or "generate function" to speed up development.

## Copilot X

Copilot X is an advanced code completion tool that provides contextual suggestions while you write code. It’s AI-powered and learns from your project context to suggest accurate and efficient code.

### Setup
1. Enable Copilot X in your GitHub settings.
![Screenshot 2024-10-14 124215](https://github.com/user-attachments/assets/15951f0b-3714-404f-bff8-39f771c0c948)

1. Install the GitHub Copilot extension for Visual Studio Code.
1. Start typing in your code editor, and Copilot X will provide inline suggestions.

![Screenshot 2024-10-14 124150](https://github.com/user-attachments/assets/9c6f898c-e43e-4403-85ad-a65eca20e4cf)

### Usage
* Accept or modify suggestions provided by Copilot X.
* Works seamlessly with various programming languages and frameworks.
* Boosts coding efficiency and helps avoid syntax errors.

## Actions

GitHub Actions is a CI/CD tool that automates workflows directly in your repository. It enables you to build, test, and deploy your code based on defined triggers and workflows.

### Setup
1. Create a .github/workflows directory in your repository.
1. Define workflows using YAML files.
1. Set triggers for workflows based on events such as pushes, pull requests, or scheduled tasks.

![Screenshot 2024-10-14 120917](https://github.com/user-attachments/assets/11e1222c-7fba-4869-85e8-8f750070d1bd)

### Usage
* Automate tasks like running tests, building code, or deploying applications.
* Integrate with third-party actions from the GitHub Marketplace.
* View workflow results in the Actions tab.

## Projects

GitHub Projects provides Kanban-style boards to manage tasks, track progress, and organize your work. It integrates seamlessly with GitHub Issues and Pull Requests for better project management.

### Setup
1. Navigate to the Projects tab in your repository.
1. Create a new project board.
![Screenshot 2024-10-10 230845](https://github.com/user-attachments/assets/4ff99f23-1812-4b68-8d31-0c90f9c7fe74)

1. Add columns (e.g., To Do, In Progress, Done) and assign tasks to each column.

         https://github.com/orgs/DrAlzahraniProjects/projects/2

![Screenshot 2024-10-10 230829](https://github.com/user-attachments/assets/210da549-218a-40cb-8623-9be664890f6d)


### Usage
* Use boards to track the status of tasks and milestones.
* Link issues or pull requests to project tasks.
* Automate task movement across columns based on status changes.

## Discussions

GitHub Discussions is a forum-like feature that helps teams and communities engage in structured conversations. It supports different categories like general chat, Q&A, announcements, ideas, and polls.

### Setup
1. Go to the Discussions tab in your repository.
1. Enable Discussions if already active.
![Screenshot 2024-10-10 231316](https://github.com/user-attachments/assets/691c312e-32c6-4f5d-b33c-4edc66c47cd2)

1. Create categories and organize discussions accordingly.

         https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/discussions

### Usage
* Start a discussion based on the category, and engage with team members or community members.
* Use it as a space for idea brainstorming, announcements, or Q&A.

## Issue Tracking

GitHub Issues allow for task creation, assignment, and tracking of project progress. It’s essential for managing bugs, feature requests, or general project tasks.

### Setup
1. Navigate to the Issues tab in your repository.
1. Click New Issue to create a task.
![Screenshot 2024-10-10 221807](https://github.com/user-attachments/assets/024000ba-da9c-4f4c-860c-af409f7bc82b)

1. Use labels, milestones, and assignees to manage tasks.

          https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/issues

### Usage
* Track project progress with individual or grouped issues.
* Use templates to standardize issue creation.
* Link issues to pull requests or project boards for traceability.

## Pull Requests

Pull Requests allow for peer review and collaboration on code changes before merging them into the main branch. It facilitates code review, discussions, and approval workflows.

### Setup
1. Go to the Pull Requests tab in your repository.
1. Click New Pull Request and select the branch to merge from.
![Screenshot 2024-10-10 220351](https://github.com/user-attachments/assets/2a92dbae-2c11-4416-82dc-643dc67e68d9)

1. Review code and request approval from peers.

           https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team1/pulls

### Usage
* Use inline comments and suggestions for code review.
* Link pull requests to related issues or project tasks.
* Ensure quality by running checks or tests before merging.
