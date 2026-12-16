# GitLab CI/CD : Release

## Module Overview

This module extends the existing GitLab CI/CD pipeline by adding a Release stage. The objective is to tag a Docker image with two identifiers and publish both tags to GitLab Container Registry.

## Part 1 — Theory

This module covers:

- **Release:** Preparing and publishing a Docker image for distribution.
- **Predefined Environment Variables:** Using GitLab variables such as `CI_COMMIT_REF_SLUG`, `CI_COMMIT_SHORT_SHA`, and registry authentication variables.
- **User-Defined Environment Variables:** Creating `IMAGE_NAME` to store the Docker image registry path.

## Part 2 — Practical Lab

The practical work includes:

1. Adding the `Release image` stage to the existing `.gitlab-ci.yml` pipeline.
2. Locating the Docker image path in GitLab Container Registry.
3. Creating the `IMAGE_NAME` CI/CD variable in GitLab project settings.
4. Configuring the `release image` job with the Docker CLI image and Docker-in-Docker service.
5. Loading the Docker image archive `alpinehelloworld.tar`.
6. Creating two image tags: one based on the branch name and another based on the short commit SHA.
7. Authenticating with GitLab Container Registry.
8. Pushing both image tags to the registry.
10. Verifying that both tags are published successfully.

## Practical Lab Documentation

The complete practical report is available in the following files:

- `GitLab CI_Practical Lab_Release.docx` — Editable Word document.
- `GitLab CI_Practical Lab_Release.pdf` — PDF version.

## Learning Outcome

After completing this lab, I can extend a GitLab CI/CD pipeline with a Release stage, configure environment variables, tag and publish Docker images, troubleshoot a Docker CLI configuration issue, and verify published image tags in GitLab Container Registry.

## Author

**Tsebaze**
