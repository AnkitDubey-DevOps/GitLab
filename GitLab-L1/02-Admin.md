
# 4. Runner, Registry and Other Features

## Q57. Where is the Runner configuration file and what does `concurrent` mean?

The Runner configuration file is located at:

`/etc/gitlab-runner/config.toml`

- `concurrent = 4` means the runner process can execute up to 4 jobs at the same time across all its registered runners.
- After changing the configuration, restart the runner:

```bash
sudo gitlab-runner restart
```

## Q58. A job is stuck in Pending state. What could be the reason?

Common reasons include:

- No runner is available or online.
- Runner tags do not match the job tags.
- The runner is paused or locked to another project.
- The runner accepts only protected branches, but the current branch is not protected.
- The concurrent job limit has been reached.

**Solution:** Check the runner configuration under **Settings → CI/CD → Runners**.

## Q59. What is GitLab Container Registry?

GitLab Container Registry is a built-in private Docker image registry available for each project.

We can use it to store and manage Docker images.

GitLab provides predefined variables to simplify the process:

```bash
docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY

docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA .

docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
```

## Q60. How do you build Docker images inside GitLab CI?

There are three common approaches:

1. **Docker-in-Docker (DinD):** Runs a Docker daemon inside a service container. It requires a privileged runner.
2. **Docker Socket:** Mount the host Docker socket into the job container.
3. **Kaniko / BuildKit:** Builds Docker images without requiring a Docker daemon or privileged mode.

Kaniko is commonly preferred for Kubernetes runners.

## Q61. What are Package Registry and GitLab Pages?

- **Package Registry:** Used to store and manage packages such as npm, Maven, PyPI, NuGet and generic packages.
- **GitLab Pages:** Used to publish static websites. A CI/CD job named `pages` publishes the content from the `public/` folder.

## Q62. What is Auto DevOps in GitLab?

Auto DevOps provides a ready-made CI/CD pipeline without requiring us to write a `.gitlab-ci.yml` file.

It can automatically perform:

- Build
- Test
- Security scanning
- Deployment to Kubernetes

It is useful for getting started quickly, but most teams customize the pipeline according to their requirements.

## Q63. What is a Release in GitLab?

A Release is a snapshot of a project associated with a Git tag.

It can contain:

- Release notes
- Downloadable assets
- Information about the released version

We can create a release using the GitLab UI, API or the `release:` keyword in a CI/CD job.

## Q64. What are Webhooks and Integrations in GitLab?

**Webhooks:** A webhook sends an HTTP POST request to another URL when an event occurs, such as a push, merge request or pipeline event.

**Integrations:** Integrations connect GitLab with other tools such as Slack, Jira, Jenkins and Kubernetes.

## Q65. What is Git LFS?

Git LFS stands for **Git Large File Storage**.

It is used to manage large files such as videos and datasets outside the main Git repository.

Instead of storing the complete file in Git, it stores a small pointer file. This helps keep the repository lightweight and makes cloning faster.

## Q66. What is Repository Mirroring?

Repository Mirroring automatically copies a repository between GitLab and another Git server.

There are two types:

- **Push Mirror:** Copies changes from GitLab to an external repository.
- **Pull Mirror:** Copies changes from an external repository to GitLab.

It is useful for repository migration and backup.

---

# 5. Security in GitLab

## Q67. What built-in security scanners does GitLab provide?

GitLab provides different security scanners:

- **SAST:** Scans source code for security vulnerabilities.
- **Secret Detection:** Finds accidentally committed passwords, tokens and keys.
- **Dependency Scanning:** Checks libraries for known vulnerabilities (CVEs).
- **Container Scanning:** Scans Docker images for vulnerabilities.
- **DAST:** Tests a running application for security issues.
- **IaC Scanning:** Checks Infrastructure as Code files for security problems.
- **License Compliance:** Checks software dependency licenses.
- **Fuzz Testing:** Tests applications using unexpected or invalid inputs.

We can enable scanners by including GitLab security templates in `.gitlab-ci.yml`.

Example:

```yaml
include:
  - template: Security/SAST.gitlab-ci.yml
```

Some security reports and features require the GitLab Ultimate tier.

## Q68. What is Shift Left in DevSecOps?

Shift Left means moving security checks and testing earlier in the development process.

Instead of finding issues in production, we identify them during development.

This helps fix problems earlier, when they are easier and cheaper to resolve.

## Q69. What is the difference between PAT, Deploy Token, Deploy Key and Project Access Token?

- **Personal Access Token (PAT):** Works on behalf of a user and has specific permissions or scopes. It is linked to an individual account.
- **Project/Group Access Token:** Creates a bot user for a specific project or group. It is useful for automation.
- **Deploy Token:** Used to read repositories, container registries or packages. It is commonly used by servers to pull code or images.
- **Deploy Key:** An SSH key that provides read or write access to a repository, usually for server access.

## Q70. How would you secure a GitLab instance?

To secure a GitLab instance, I would follow these practices:

- Enable Two-Factor Authentication (2FA) or SSO.
- Follow the principle of least privilege.
- Protect important branches and tags.
- Configure merge request approvals.
- Use masked and protected CI/CD variables.
- Restrict runner access.
- Keep GitLab and runners updated.
- Enable HTTPS.
- Rotate access tokens regularly.
- Monitor audit logs.

---

# 6. GitLab Administration (Self-Managed)

## Q71. What are the main components of GitLab?

The main GitLab components are:

- **NGINX:** Works as a web server and reverse proxy.
- **Workhorse:** Handles large file uploads and downloads.
- **Puma:** Runs the main GitLab Rails web application.
- **Sidekiq:** Processes background jobs such as emails, webhooks and pipeline-related tasks.
- **Gitaly:** Handles Git repository operations.
- **PostgreSQL:** Stores GitLab metadata and application data.
- **Redis:** Used for caching and job queues.
- **GitLab Shell:** Provides SSH access to Git repositories.

## Q72. What are the important GitLab configuration files and commands?

Some important files and commands are:

**Configuration file:**

```bash
/etc/gitlab/gitlab.rb
```

After making configuration changes, run:

```bash
sudo gitlab-ctl reconfigure
```

**Useful commands:**

```bash
sudo gitlab-ctl status
sudo gitlab-ctl restart
sudo gitlab-ctl tail
```

- Logs are stored in `/var/log/gitlab/`.
- Application data is stored in `/var/opt/gitlab/`.

**Health check:**

```bash
sudo gitlab-rake gitlab:check
```

## Q73. How do you back up and restore GitLab?

To create a GitLab backup:

```bash
sudo gitlab-backup create
```

To restore a backup:

```bash
sudo gitlab-backup restore BACKUP=<timestamp>
```

Important points:

- Backups are stored in `/var/opt/gitlab/backups`.
- The `gitlab.rb` and `gitlab-secrets.json` files are not included in the backup, so we need to copy them separately.
- Restore requires the same GitLab version.

## Q74. How do you upgrade GitLab?

I would follow these steps:

1. Take a complete backup of GitLab.
2. Check the official upgrade path because we may not be able to skip major versions.
3. Upgrade the GitLab package.
4. Run the reconfigure command.
5. Verify that GitLab is working properly.
6. Upgrade GitLab Runners to compatible versions.

Example:

```bash
sudo apt install gitlab-ce=<version>
sudo gitlab-ctl reconfigure
```

## Q75. How do you integrate LDAP, SAML or SSO with GitLab?

We can configure LDAP, SAML or SSO authentication in the GitLab configuration file:

`/etc/gitlab/gitlab.rb`

For LDAP, we use:

```ruby
gitlab_rails['ldap_servers']
```

For SAML/SSO, we configure the required OmniAuth provider settings.

After configuration, run:

```bash
sudo gitlab-ctl reconfigure
```

Users can then log in using their company credentials.

## Q76. How do you move or migrate projects in GitLab?

There are different ways to migrate projects:

- **Export/Import Project:** Available under Settings → General → Advanced.
- **Group Migration:** Used to migrate groups and their projects.
- **Importers:** GitLab provides importers for platforms such as GitHub and Bitbucket.
- **Full Instance Migration:** Use GitLab backup and restore.

## Q77. How do you scale GitLab or make it highly available?

To scale GitLab, we can:

- Move the database, Redis and Gitaly cluster to separate servers.
- Add multiple GitLab application nodes behind a load balancer.
- Use autoscaling runners to handle changing pipeline workloads.
- Follow GitLab Reference Architectures based on the number of users.

This helps improve performance, availability and scalability.

## Q78. How do you monitor GitLab?

We can monitor GitLab using:

- **Prometheus:** Collects metrics.
- **Grafana:** Displays monitoring dashboards.
- `/-/metrics`: Provides GitLab metrics.
- `/-/health`: Checks application health.
- `/-/readiness`: Checks whether GitLab is ready to accept traffic.
- `/-/liveness`: Checks whether the application is alive.
- **Log Analysis:** Helps identify errors and performance issues.

## Q79. What are Pipeline Minutes, Quotas and Cleanup in GitLab?

GitLab SaaS free tiers have limits on CI/CD pipeline minutes.

We can reduce pipeline usage by:

- Using caching for dependencies.
- Using `rules:changes` to skip unnecessary jobs.
- Using `interruptible` to cancel outdated pipelines.
- Using our own runners instead of shared runners.

We can also configure `expire_in` for job artifacts to automatically remove old artifacts and save storage.

---

# 7. Scenario-Based GitLab Interview Questions

## Scenario 1: A developer accidentally pushed a password to the repository. What would you do?

**Problem:** A password or secret was accidentally committed and pushed to GitLab.

**Solution:**

1. Immediately revoke or rotate the exposed secret. Removing it from the repository is not enough because it may already be compromised.
2. Remove the secret from Git history using `git filter-repo` or BFG.
3. Force-push the cleaned history and inform the team to re-clone the repository.
4. Enable Secret Detection and push rules to prevent similar issues in the future.

## Scenario 2: A pipeline is stuck in Pending state forever. How would you troubleshoot it?

**Possible causes:**

- No runner is online.
- Job tags do not match runner tags.
- Runner is paused or locked.
- Runner only accepts protected branches.
- The concurrent job limit is full.

**Solution:**

1. Check runner status.
2. Verify that job tags match runner tags.
3. Check whether the runner is paused or restricted.
4. Start or restart the runner if required.
5. Enable the "Run untagged jobs" option if the job does not have tags.

Useful commands:

```bash
gitlab-runner status
sudo gitlab-runner restart
```

## Scenario 3: Your pipeline takes 40 minutes to complete. How would you improve its performance?

I would try the following approaches:

- Add caching for dependencies.
- Use `needs` to allow jobs to run without waiting for the entire previous stage.
- Run tests in parallel.
- Use smaller Docker images.
- Use `rules:changes` to skip unnecessary jobs.
- Add more powerful runners or configure autoscaling.
- Use `interruptible` to cancel outdated pipelines.

These changes can reduce pipeline execution time.

## Scenario 4: You want production deployment to happen only after manual approval. How would you configure it?

I would configure the deployment job with:

- `when: manual` to require manual execution.
- `rules` to allow deployment only from the main branch.
- **Protected Environments** to restrict deployment access to specific roles.
- Approval rules for additional authorization.
- `resource_group: production` to prevent overlapping production deployments.

## Scenario 5: The same application code needs to be deployed to Dev, Staging and Production with different configurations. How would you handle it?

I would follow the **Build Once, Deploy Many** approach.

1. Build the application once.
2. Use the same artifact or Docker image across all environments.
3. Configure environment-scoped variables for Dev, Staging and Production.
4. Configure Dev for automatic deployment.
5. Deploy to Staging after merging.
6. Keep Production deployment manual.

This ensures that the same application version is promoted across environments with different configurations.

## Scenario 6: Developers are directly pushing code to the main branch and breaking it. How would you prevent this?

I would protect the main branch.

- Disable direct pushes to main.
- Require developers to create Merge Requests.
- Enable the "Pipelines must succeed" option.
- Configure mandatory merge request approvals.
- Use CODEOWNERS to require approval from responsible team members.
- Optionally enable Merge Trains.

This ensures that code is reviewed and tested before merging into main.

## Scenario 7: A job works locally but fails in GitLab CI. How would you troubleshoot it?

I would compare the local and CI environments.

Possible reasons:

- Different Docker image or tool versions.
- Missing environment variables.
- Required files or artifacts are missing.
- Incorrect working directory.
- Network or permission differences.

**Solution:**

1. Check the CI job logs.
2. Run the same commands locally using the exact Docker image used in CI.
3. Verify environment variables and file paths.
4. Pin tool versions instead of using `latest`.

For example, use `node:20.11` instead of `node:latest`.

## Scenario 8: Two pipelines are running for the same commit. How would you avoid duplicate pipelines?

This usually happens when GitLab creates both a branch pipeline and a Merge Request pipeline.

We can use `workflow:rules` to control pipeline creation.

For example:

```yaml
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH && $CI_OPEN_MERGE_REQUESTS
      when: never
    - if: $CI_COMMIT_BRANCH
```

This allows the Merge Request pipeline to run and prevents the duplicate branch pipeline when an open Merge Request exists.

## Scenario 9: You need to share one CI/CD pipeline template across 50 projects. How would you do it?

I would create a central GitLab project to store reusable CI/CD templates.

Then, other projects can include the template using:

```yaml
include:
  - project: 'group/central-ci-templates'
    ref: 'v1.0'
    file: '/templates/build.yml'
```

Another option is to use the **GitLab CI/CD Catalog**.

This makes it easier to maintain common pipeline standards, security scans and build steps from one central location.

## Scenario 10: A production deployment breaks the application. How would you roll back?

I would follow these steps:

1. Go to **Operate → Environments → Production**.
2. Redeploy the previous successful deployment.
3. Alternatively, run the pipeline using the last stable tag or commit.
4. Use `git revert` to revert the problematic commit and allow the pipeline to deploy the corrected version.

To reduce deployment risks in the future, we can use Blue-Green or Canary deployments.

## Scenario 11: Secrets should never appear in GitLab job logs. How would you handle this?

I would follow these practices:

- Store secrets as CI/CD variables.
- Mark variables as **Masked** and **Protected**.
- Never print secrets using `echo`.
- Avoid enabling `CI_DEBUG_TRACE`.
- Prefer external secret managers such as Vault or cloud secret services.
- Use short-lived OIDC tokens wherever possible.

Masked variables must follow GitLab's format requirements, such as a minimum length of 8 characters and no spaces.

## Scenario 12: A Docker build job fails with "Cannot connect to the Docker daemon". How would you fix it?

This error usually occurs because the Docker executor does not have access to a Docker daemon.

There are different solutions:

1. Configure Docker-in-Docker using the `docker:dind` service and a privileged runner.
2. Mount the host Docker socket into the job container.
3. Use Kaniko or BuildKit to build images without requiring a Docker daemon.

Example using Docker-in-Docker:

```yaml
services:
  - docker:dind

variables:
  DOCKER_HOST: tcp://docker:2376
```

## Scenario 13: You want to run a job only when specific files change in a monorepo. How would you configure it?

We can use `rules:changes` in `.gitlab-ci.yml`.

Example:

```yaml
build-frontend:
  script:
    - npm run build
  rules:
    - changes:
        - frontend/**/*
```

This job runs only when files inside the frontend folder change.

For large monorepos, we can also use parent-child pipelines with separate child pipelines for different folders.

## Scenario 14: You need to run a pipeline every night at 2 AM. How would you configure it?

We can use **GitLab CI/CD Pipeline Schedules**.

Steps:

1. Go to **CI/CD → Schedules**.
2. Select **New schedule**.
3. Configure the cron expression:

```text
0 2 * * *
```

4. Select the required branch and timezone.
5. Add pipeline variables if required.

In `.gitlab-ci.yml`, we can identify scheduled pipelines using:

```yaml
rules:
  - if: '$CI_PIPELINE_SOURCE == "schedule"'
```

## Scenario 15: A change in the application repository should trigger deployment in another repository. How would you achieve this?

We can use a **Multi-Project Pipeline**.

Example:

```yaml
trigger:
  project: group/deploy-repo
  branch: main
```

We can pass variables such as the Docker image tag to the deployment repository.

Another option is to use the GitLab Trigger API with a trigger token.

## Scenario 16: The GitLab Runner machine disk is full and jobs are failing. How would you fix it?

This can happen when Docker images, containers and caches consume too much disk space.

I would:

1. Remove unused Docker resources:

```bash
docker system prune -af
```

2. Configure scheduled cleanup using cron.
3. Clean up runner caches.
4. Set shorter artifact expiry periods using `expire_in`.
5. Monitor disk usage regularly.

For autoscaling runners, the virtual machines can be destroyed after the jobs are completed.

## Scenario 17: A new developer cannot push code to a GitLab project and gets a 403 or Permission Denied error. How would you troubleshoot it?

I would check the following:

- Verify that the developer has the required role, such as Developer or higher.
- Check whether the target branch is protected.
- Verify that the SSH key or Personal Access Token is valid and added to GitLab.
- Check whether the correct remote repository URL is configured.
- If using HTTPS with 2FA enabled, use a Personal Access Token instead of the account password.

## Scenario 18: You want to prevent merging when high or critical security vulnerabilities are found. How would you configure this?

I would:

1. Enable SAST scanning.
2. Enable Dependency Scanning.
3. Enable Container Scanning.
4. Configure Security Policies or Merge Request Approval Rules.
5. Require approval from the security team when new high or critical vulnerabilities are found.

Some of these security policy and approval capabilities require GitLab Ultimate.

## Scenario 19: GitLab was upgraded, and now runners are behaving strangely. How would you troubleshoot it?

I would first check whether the GitLab Runner version is compatible with the GitLab server version.

Steps:

1. Check GitLab and Runner versions.
2. Upgrade the Runner package if required.
3. Check the runner configuration file.
4. Verify the runner registration.
5. Check runner logs for errors.

Useful commands:

```bash
gitlab-runner verify

sudo journalctl -u gitlab-runner
```

Ideally, keep the Runner minor version aligned with the GitLab server version.

## Scenario 20: A long-running feature branch has many merge conflicts. How would you resolve and prevent them?

I would regularly update the feature branch with the latest changes from the main branch.

Steps:

1. Fetch the latest changes:

```bash
git fetch
```

2. Rebase the feature branch on the latest main branch:

```bash
git rebase origin/main
```

Alternatively, merge main into the feature branch.

3. Resolve conflicts file by file.
4. Run tests to verify the changes.
5. After rebasing, push the changes using:

```bash
git push --force-with-lease
```

**Prevention:** Keep feature branches small and short-lived, and regularly sync them with the main branch.
