# Branches and deployment

## Branch roles

- The GitHub repository default branch is `main` (`origin/HEAD -> origin/main`). It is the repository's default integration branch.
- `new` is the current operational production branch: the latest successful Vercel **Production** deployment is commit [`fdee517050aea56be84dd8e05a8d0af42fa03577`](https://github.com/PierreDillard/EPR/commit/fdee517050aea56be84dd8e05a8d0af42fa03577), the HEAD of `origin/new` when verified.
- The working branch is `new`, tracking `origin/new`.
- The workflow configuration currently names `new` as `DEFAULT_BRANCH`. Treat it as the workflow's operational default; changing that policy requires an explicit decision, not an assumption based solely on GitHub's default branch.

## Deployment facts

- Hosting and deployment provider: Vercel.
- The verified production deployment for `fdee517` completed successfully on 2026-03-28. Its deployment URL was `https://epr-n8nqq4oqq-pierredillards-projects.vercel.app`.
- Vercel records the deployment by commit SHA, not by branch name. Before a release or rollback, verify the current production deployment and which remote branches contain its SHA; do not infer it from the GitHub default branch.

## Important divergence

- At verification, local `main` was 95 commits ahead of `origin/main`. It must not be used as evidence of what is deployed; compare against the remote branch and Vercel deployment SHA first.

## Evidence

- Git remote: `origin = git@github.com:PierreDillard/EPR.git`.
- [GitHub deployment history](https://github.com/PierreDillard/EPR/deployments) and the latest deployment's GitHub status were inspected during workflow-kit setup.
