# Contributing to mozdev-platform

Welcome! We are thrilled that you are interested in contributing to the **mozdev-platform**. This project is a partnership between **Zedecks IT Open Source Initiative** and **Edmilson Muacigarro (iradoweck)**.

This is a community platform, and your contributions help build Mozambique and Africa's digital infrastructure.

By participating, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).

---

## 💡 Contribution Philosophy
*   **Be Welcoming**: Everyone was a beginner once. Help others learn.
*   **Clean Code & Clear Docs**: Code that is easy to read is easy to maintain. Keep comments informative.
*   **Small, Focused Pull Requests**: Send one PR per feature or bug fix. It keeps reviews fast and accurate.

---

## 🛠️ Local Development Setup

This project uses a monorepo architecture managed by **pnpm Workspaces**.

### Prerequisites
Make sure you have the following installed on your machine:
*   [Node.js](https://nodejs.org/) (v18.0.0 or higher)
*   [pnpm](https://pnpm.io/) (v8.0.0 or higher)
*   [PHP](https://www.php.net/) (v8.2 or higher)
*   [Composer](https://getcomposer.org/)
*   [MySQL / MariaDB](https://mariadb.org/)
*   [Meilisearch](https://www.meilisearch.com/) (Optional for local development, fallback mock is available)

### Repository Setup
1.  **Clone the repository**:
    ```bash
    git clone https://github.com/zedecks/mozdev-platform.git
    cd mozdev-platform
    ```

2.  **Install Frontend Node Dependencies**:
    ```bash
    pnpm install
    ```

3.  **Setup Backend API (Laravel)**:
    Navigate to the api folder and set up Laravel:
    ```bash
    cd apps/api
    composer install
    cp .env.example .env
    php artisan key:generate
    ```
    *Configure your local database settings in the newly created `.env` file.*

4.  **Run Migrations & Seeders**:
    ```bash
    php artisan migrate --seed
    ```

### Running the App Locally
You can run the frontend and backend servers concurrently from the monorepo root:
*   **Start the backend API**: `pnpm api:dev` or run `php artisan serve` in `apps/api`.
*   **Start the frontend**: `pnpm dev`.

## 🌿 Branching Strategy & Protection
To maintain the stability of the platform, we use the following branching model:

*   **`main`**: The stable production branch. **Direct pushes are disabled (Branch Protection)**. Merges to `main` are only performed via Pull Requests from the `devlab` branch after rigorous review and verification.
*   **`devlab`**: The active integration and development branch. **All developers must submit their pull requests targeting `devlab`**. This ensures new changes are tested together before being promoted to `main`.
*   **Feature/Bugfix branches**: Created by contributors (e.g. `feature/my-feature` or `bugfix/fix-issue`) based off the `devlab` branch.

Always create a descriptive branch for your work based on `devlab`. Use the following format:
*   `feature/feature-name` — for new features.
*   `bugfix/bug-description` — for fixing existing issues.
*   `hotfix/issue-description` — for urgent production fixes.
*   `docs/doc-topic` — for updating or adding documentation.
*   `chore/task-name` — for updates that don't affect source files (e.g., config changes, dependencies).

---

## 📝 Commit Conventions

We enforce **Conventional Commits** format. This allows automated changelog generation and easier review.

Format:
```text
type(scope): description
```

### Allowed Types:
*   `feat`: A new feature (e.g., `feat(auth): add GitHub OAuth integration`)
*   `fix`: A bug fix (e.g., `fix(search): repair Meilisearch typo tolerance`)
*   `docs`: Documentation changes (e.g., `docs(readme): update branding colors`)
*   `style`: Formatting, missing semi-colons (no code changes) (e.g., `style(ui): align neon button margins`)
*   `refactor`: Refactoring code without behavior change (e.g., `refactor(api): clean up profile controllers`)
*   `test`: Adding or correcting tests (e.g., `test(auth): add profile registration test`)
*   `chore`: Updating build scripts, dependencies (e.g., `chore(deps): upgrade tailwindcss`)

---

## 📬 Submitting a Pull Request (PR)

1.  **Fork the repository** and clone it locally.
2.  Create your branch from the **`devlab`** branch: `git checkout -b feature/my-feature devlab`.
3.  Implement your changes, ensure your code is linted and tests pass.
4.  Commit your changes using conventional commit formats.
5.  Push to your fork and submit a Pull Request targeting our **`devlab`** branch.
6.  Link your PR to any open issue it resolves (e.g., `Closes #123`).
7.  The project maintainers will review your changes and provide feedback. Thank you for your contribution!
