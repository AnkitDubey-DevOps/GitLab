
# GitLab Interview Questions and Answers

# 1. GitLab Basics

## Q1. What is GitLab?

GitLab is a web-based DevOps platform that helps manage the complete software development lifecycle in one place.

It provides features like:

- **Git Repository:** To store and manage source code.
- **Issues and Boards:** To plan and track tasks.
- **Merge Requests:** To review and merge code changes.
- **CI/CD:** To automate build, test, and deployment.
- **Container Registry:** To store Docker images.
- **Security Scanning:** To identify security issues in code.

**Example:** Git is like an engine that tracks code changes, while GitLab is the complete car that provides everything needed to manage software development.

## Q2. What is the difference between Git and GitLab?

- **Git:** Git is a free and distributed version control tool used to track changes in source code on a local machine.
- **GitLab:** GitLab is a web-based platform that hosts Git repositories and provides additional features like CI/CD, code reviews, and access management.

**Important Points:**
- We can use Git without GitLab.
- GitLab uses Git to manage source code.

## Q3. GitLab vs GitHub vs Bitbucket - What are the main differences?

All three platforms are used to host Git repositories and collaborate on code.

The main differences are:

- **GitLab:** Provides built-in CI/CD using `.gitlab-ci.yml` and offers many DevOps features in one platform.
- **GitHub:** Provides CI/CD using GitHub Actions.
- **Bitbucket:** Provides CI/CD using Bitbucket Pipelines.
- GitLab supports self-hosting through its Community Edition.
- GitLab uses the term **Merge Request (MR)**, while GitHub uses **Pull Request (PR)**.
- GitLab provides Groups and Subgroups to organize projects.

## Q4. What are GitLab editions and deployment types?

GitLab provides different ways to use and deploy its platform.

**Deployment Types:**

- **GitLab.com (SaaS):** GitLab hosts and manages everything. We don't need to manage any server.
- **Self-managed:** We install GitLab on our own server, VM, or Kubernetes cluster. We are responsible for upgrades, backups, and maintenance.

**Editions:**

- **Free:** Provides basic GitLab features.
- **Premium:** Provides additional team collaboration and management features.
- **Ultimate:** Provides advanced security and compliance features.

GitLab also has two editions:

- **Community Edition (CE):** Free and open-source.
- **Enterprise Edition (EE):** Includes additional enterprise features.

## Q5. What is a Project, Group, and Subgroup in GitLab?

- **Project:** A project contains a Git repository along with its issues, merge requests, CI/CD pipelines, wiki, and registry.
- **Group:** A group is used to organize multiple projects under one team or department. Permissions and CI/CD variables can be managed at the group level.
- **Subgroup:** A subgroup is created inside another group to organize projects further.

**Example:**

`company/payments/backend-api`

Here:
- `company` is the main group.
- `payments` is the subgroup.
- `backend-api` is the project.

## Q6. What are visibility levels in GitLab?

GitLab provides three main visibility levels:

- **Private:** Only users who are added as members can access the project.
- **Internal:** Any logged-in user on the self-managed GitLab instance can access it.
- **Public:** Anyone on the internet can access the project without logging in.

## Q7. Explain user roles and permissions in GitLab.

GitLab provides different user roles to control what users can do in a project or group.

From lowest to highest:

1. **Guest:** Can view and comment on issues.
2. **Reporter:** Can read code, create issues, and download artifacts.
3. **Developer:** Can push code to non-protected branches, create merge requests, and run pipelines.
4. **Maintainer:** Can manage project settings, runners, protected branches, and merge code into protected branches.
5. **Owner:** Has full control over the group, including deleting it and managing billing.

GitLab also provides Planner and Minimal Access roles in newer versions.

**Important:** We should follow the *Principle of Least Privilege*, which means giving users only the permissions they need to perform their work.

## Q8. What is a Merge Request (MR) in GitLab?

A Merge Request is used to merge code changes from one branch into another branch, usually the main branch.

It allows team members to:

- Review code changes.
- Check the difference between branches.
- Add comments and suggestions.
- Run CI/CD pipelines.
- Get approvals before merging.

**Example:** Instead of directly pushing code to the main branch, a developer creates a Merge Request. Other team members review and test the changes before merging.

This helps maintain code quality and prevents unreviewed changes.

## Q9. What are Issues, Labels, Milestones, and Boards in GitLab?

These features help teams plan and manage their work.

- **Issue:** Used to track a task, bug, or new feature.
- **Label:** Used to categorize issues, such as bug, urgent, or frontend.
- **Milestone:** Used to group issues and merge requests for a particular deadline or sprint.
- **Board:** Provides a Kanban view where issues can move between columns like To Do, Doing, and Done.

**Important:** If we write `Closes #12` in a Merge Request description, GitLab automatically closes issue number 12 when the MR is merged.

## Q10. What is a Protected Branch in GitLab?

A protected branch is a branch where we apply restrictions to control who can push or merge code.

For example, we can protect the `main` branch so that:

- Developers cannot push code directly.
- Only users with the required permissions can merge changes.
- Force push can be blocked.

**Why do we use it?**

Protected branches prevent accidental or unauthorized changes to important branches, especially production code.

## Q11. What are the three merge methods in a GitLab project?

GitLab provides three main merge methods:

1. **Merge Commit:** Always creates an additional merge commit. The history shows where branches were merged.
2. **Merge Commit with Semi-linear History:** The source branch must be rebased first, and then GitLab creates a merge commit.
3. **Fast-forward Merge:** Does not create a merge commit. It keeps the Git history in a straight line, so the source branch must be up to date with the target branch.

**Squash Commits:** This is a separate option that combines all commits from a Merge Request into one commit.

## Q12. What is CODEOWNERS in GitLab?

CODEOWNERS is a file used to assign specific people or teams as owners of particular files or directories.

When someone creates a Merge Request that changes those files, the assigned owners are required reviewers according to the approval rules.

**Example:**

`/terraform/ @devops-team`

This means the DevOps team owns the Terraform directory.

## Q13. What are Approval Rules in GitLab?

Approval Rules define how many approvals are required before a Merge Request can be merged.

We can configure approvals from specific users or groups.

For example:
- A Merge Request may require two approvals.
- We can prevent the author from approving their own changes.
- We can require approvals from specific teams.

**Why do we use them?**

They help maintain code quality, security, and proper code reviews.

## Q14. What are GitLab Wiki and Snippets?

- **Wiki:** A built-in documentation feature in GitLab used to maintain project-related information. It is also stored as a Git repository.
- **Snippets:** Used to share small pieces of code or text, similar to GitHub Gists.

## Q15. How do you authenticate to GitLab?

There are different ways to authenticate to GitLab:

1. **HTTPS:** We can access repositories using a username and Personal Access Token (PAT).
2. **SSH Key:** Generate an SSH key using `ssh-keygen` and add the public key to your GitLab profile.
3. **Deploy Tokens and Deploy Keys:** Used to provide limited access to servers and CI/CD jobs.
4. **2FA and SSO:** Used for additional security and enterprise authentication through services like SAML, LDAP, and OAuth.

# 2. Git Commands Often Asked in GitLab Interviews

## Q16. What is the difference between Clone, Fork, and Branch?

- **Clone:** Downloads a copy of a Git repository from the server to our local machine.
- **Fork:** Creates a copy of someone else's project under our own GitLab account.
- **Branch:** Creates a separate line of development inside the same repository.

**Example:** We clone a repository to work locally, create a branch to develop a feature, and use a fork when contributing to a project we don't own.

## Q17. What is the difference between git fetch and git pull?

- **git fetch:** Downloads the latest changes from the remote repository but does not merge them into our current branch.
- **git pull:** Downloads the latest changes and merges them into our current branch.

We can also use `git pull --rebase` to update our branch using rebase and maintain a cleaner history.

**In simple words:** Fetch only downloads changes, while pull downloads and integrates them.

## Q18. What is the difference between git merge and git rebase?

- **Git Merge:** Combines changes from two branches and usually creates a merge commit. It preserves the existing branch history.
- **Git Rebase:** Moves our commits on top of the latest target branch commits. It creates a cleaner, straight-line history but changes commit IDs.

**Important:** We should avoid rebasing a shared branch because it rewrites commit history and can affect other developers.

## Q19. What is the difference between git reset and git revert?

- **Git Reset:** Moves the current branch pointer to an earlier commit. It is mainly used for local changes and can rewrite Git history.

  - `--soft`: Keeps changes staged.
  - `--mixed`: Keeps changes unstaged.
  - `--hard`: Removes changes completely from the working directory.

- **Git Revert:** Creates a new commit that reverses the changes made by an earlier commit.

**Important:** Reset is generally used for local, unpushed changes, while revert is safer for shared branches because it does not remove existing commit history.

## Q20. What is git stash?

Git stash is used to temporarily save uncommitted changes so that we can switch to another branch without committing our current work.

Common commands:

- `git stash` - Saves the current changes.
- `git stash pop` - Applies the saved changes and removes them from the stash.
- `git stash list` - Shows all saved stashes.

## Q21. What is Cherry-pick in Git?

Git cherry-pick is used to apply one specific commit from another branch to our current branch.

**Command:**

`git cherry-pick <commit-id>`

**Example:** If a hotfix is committed on one branch and we need the same fix in a release branch, we can use cherry-pick instead of merging the entire branch.

## Q22. How do you resolve a Merge Conflict in Git?

A merge conflict happens when Git cannot automatically combine changes from different branches.

We can resolve it using these steps:

1. Run `git status` to identify conflicted files.
2. Open the conflicted file and find the conflict markers.
3. Edit the file and keep the correct changes.
4. Remove the conflict markers.
5. Run `git add <file>`.
6. Complete the merge using `git commit`, or continue the rebase using `git rebase --continue`.

GitLab also provides a web-based conflict editor inside Merge Requests for simple conflicts.

## Q23. What is .gitignore in Git?

`.gitignore` is a file used to specify which files or directories Git should not track.

**Example:**

```gitignore
node_modules/
*.log
.env
```

These files will be ignored if they are not already tracked by Git.

If a file is already committed, we need to remove it from Git tracking using:

`git rm --cached <file>`

## Q24. What is a Git Tag? What is the difference between Lightweight and Annotated Tags?

A Git tag is a fixed reference to a specific commit. It is generally used to mark release versions such as `v1.2.0`.

There are two types:

- **Lightweight Tag:** A simple pointer to a commit. It does not store additional information.
- **Annotated Tag:** Stores additional information like the tag creator, date, and message.

**Example of an annotated tag:**

`git tag -a v1.2.0 -m "Release version 1.2.0"`

Annotated tags are generally preferred for releases.

In GitLab, creating a tag can also trigger a release pipeline.

## Q25. What are the common branching strategies in Git?

There are three commonly used branching strategies:

1. **GitFlow:** Uses main, develop, feature, release, and hotfix branches. It is suitable for projects with scheduled releases.
2. **GitLab Flow:** Developers work on feature branches and merge changes into main, with environment branches such as staging and production when required.
3. **Trunk-Based Development:** Developers create short-lived branches and merge changes into the main branch frequently. It requires strong CI/CD practices.

## Q26. What are git log, diff, blame, and bisect?

These are Git commands used to check and troubleshoot code changes.

- **git log:** Shows the commit history.
- **git diff:** Shows the differences between files or commits.
- **git blame:** Shows who last modified each line of a file.
- **git bisect:** Uses binary search to identify which commit introduced a bug.

# 3. CI/CD Fundamentals

## Q27. What is CI, Continuous Delivery, and Continuous Deployment?

These are three important concepts in DevOps.

1. **Continuous Integration (CI):** Developers frequently merge code changes into a shared repository. Every change is automatically built and tested to identify issues early.

2. **Continuous Delivery:** Code is automatically built and tested and kept ready for production. However, production deployment requires manual approval.

3. **Continuous Deployment:** Every code change that passes all required tests is automatically deployed to production without manual approval.

**In simple words:**
- CI = Automatically build and test code.
- Continuous Delivery = Keep code ready for deployment.
- Continuous Deployment = Automatically deploy code to production.

## Q28. What is .gitlab-ci.yml?

`.gitlab-ci.yml` is a YAML configuration file placed in the root directory of a Git repository.

It defines how the GitLab CI/CD pipeline should work.

We use it to define:

- Stages
- Jobs
- Scripts or commands
- Runner requirements
- Pipeline rules

Whenever a pipeline is triggered, GitLab reads this file and executes the defined jobs.

**Important:** Pipeline as Code means CI/CD configuration is stored in the repository and managed like normal source code.

## Q29. Explain Pipeline, Stage, and Job in GitLab.

These are the three main components of a GitLab CI/CD pipeline.

- **Pipeline:** The complete automated process triggered by an event like a code push or Merge Request.
- **Stage:** A group of jobs. Stages generally run in a defined order, such as build, test, and deploy.
- **Job:** An individual task that executes specific commands.

**Example:**

```yaml
stages:
  - build
  - test
  - deploy

build-job:
  stage: build
  script:
    - echo "Compiling"
    - make build
```

**Important Points:**
- Stages run in sequence.
- Jobs within the same stage can run in parallel.
- The next stage normally starts after the previous stage succeeds.

## Q30. What is a GitLab Runner?

A GitLab Runner is an application or agent that executes CI/CD jobs.

GitLab Server manages the pipeline and decides which jobs need to run. The Runner picks up those jobs, executes the commands, and sends the results back to GitLab.

**Example:** GitLab is like a manager who assigns tasks, and the Runner is the worker who performs those tasks.

## Q31. What are the different types of GitLab Runners?

GitLab provides three main types of runners:

1. **Shared Runners:** Available to multiple projects on a GitLab instance.
2. **Group Runners:** Available to all projects within a particular group.
3. **Project Runners:** Assigned to a specific project.

**Example:** We can use a dedicated project runner when a project needs special resources, such as GPU access, a secure network, or production access.

## Q32. What are Executors in GitLab Runner?

An executor defines how a GitLab Runner executes CI/CD jobs.

Common executor types are:

- **Shell Executor:** Runs commands directly on the runner machine.
- **Docker Executor:** Runs each job inside a Docker container. It provides a clean and isolated environment.
- **Kubernetes Executor:** Runs each job as a pod inside a Kubernetes cluster.
- **Docker Autoscaler / Instance Executor:** Automatically creates cloud instances or machines when jobs need to run.
- **SSH, VirtualBox, and Parallels:** Other executor options used in specific environments.

## Q33. How do you register a GitLab Runner?

We can register a GitLab Runner using the following command:

```bash
sudo gitlab-runner register
```

During registration, we provide:

- GitLab URL
- Runner authentication token
- Runner description
- Executor type

In current GitLab versions, we generally create a runner from:

**Settings → CI/CD → Runners**

GitLab provides an authentication token, usually starting with `glrt-`.

The runner configuration is stored in:

`/etc/gitlab-runner/config.toml`

**Important:** The older registration-token method is deprecated.

## Q34. What are Runner Tags in GitLab?

Runner tags are labels assigned to GitLab Runners.

They help GitLab identify which runner should execute a particular job.

**Example:**

```yaml
deploy:
  script:
    - echo "Deploying application"
  tags:
    - prod
```

This job will run only on a runner that has the `prod` tag and is available to the project.

**Why do we use them?**

They help assign jobs to the correct runner based on requirements like Linux, Docker, or production access.

## Q35. What are Artifacts in GitLab CI/CD?

Artifacts are files generated by a CI/CD job that we want to save and use later.

Examples include:

- Build files
- Test reports
- JAR files
- Application packages

We can also pass artifacts from one job to another job.

**Example:**

```yaml
build:
  script:
    - make build
  artifacts:
    paths:
      - dist/
    expire_in: 1 week
```

Here, the `dist/` directory is saved as an artifact for one week.

## Q36. What is the difference between Cache and Artifacts in GitLab?

Both cache and artifacts are used to store files, but their purposes are different.

**Cache:**
- Used to speed up pipeline execution.
- Stores reusable dependencies such as `node_modules` or Maven packages.
- It is best-effort, so jobs should still work without the cache.

**Artifacts:**
- Used to store files generated by jobs.
- Can be passed to later jobs.
- Can be downloaded from the GitLab UI.

**Easy way to remember:**

- Cache = Improves speed.
- Artifacts = Stores job results.

## Q37. What are CI/CD Variables in GitLab? What are their types?

CI/CD variables are key-value pairs used to pass configuration values and settings to pipeline jobs.

There are different types:

1. **Predefined Variables:** Automatically provided by GitLab.

   Examples:
   - `CI_COMMIT_SHA`
   - `CI_COMMIT_BRANCH`
   - `CI_PROJECT_NAME`
   - `CI_PIPELINE_ID`
   - `CI_REGISTRY_IMAGE`

2. **Custom Variables:** Created by developers in `.gitlab-ci.yml` or through GitLab Settings.

3. **Masked Variables:** Hide sensitive variable values in job logs.

4. **Protected Variables:** Available only to pipelines running on protected branches or tags.

5. **File Variables:** GitLab saves the variable value into a temporary file, and the variable contains the file path. These are useful for certificates and kubeconfig files.

Variables can be configured at the project, group, or instance level.

## Q38. Where should we store secrets in GitLab?

We should never store passwords, API keys, or other sensitive information directly in the Git repository or `.gitlab-ci.yml` file.

Instead, we can use:

- **Masked CI/CD Variables:** To hide sensitive values from job logs.
- **Protected CI/CD Variables:** To make secrets available only to protected branches or tags.
- **External Secrets Managers:** Tools like HashiCorp Vault and AWS Secrets Manager.

For better security, we can use OIDC/JWT authentication to access external secrets without storing long-lived credentials in GitLab.

## Q39. What are before_script and after_script in GitLab?

Both are used to execute commands before and after the main job script.

- **before_script:** Executes commands before the main script. For example, installing tools or logging into a registry.
- **after_script:** Executes commands after the main script, even if the job fails. It is commonly used for cleanup tasks.

**Important:** `after_script` runs in a separate shell, so variables created inside the main script are not available there.

## Q40. What are rules, only, and except in GitLab CI/CD?

These keywords control when a CI/CD job should run.

- **only:** Specifies when a job should run.
- **except:** Specifies when a job should not run.
- **rules:** A modern and more flexible way to control job execution.

`only` and `except` are older approaches, and `rules` is generally preferred.

**Example:**

```yaml
deploy:
  script:
    - ./deploy.sh
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: on_success
    - when: never
```

Here, the deploy job runs only when the branch is `main`.

Other useful rule conditions include:

- `changes:` - Runs when specific files change.
- `exists:` - Checks whether specific files exist.
- `when: manual` - Requires manual execution.
- `allow_failure:` - Allows the job to fail without failing the complete pipeline.

## Q41. Explain the different when options in GitLab CI/CD.

The `when` keyword controls when a job should execute.

Common options are:

- **on_success:** Runs when previous stages succeed. This is the default.
- **on_failure:** Runs when a previous stage fails.
- **always:** Runs regardless of the previous job's result.
- **manual:** Requires a user to click and start the job.
- **delayed:** Runs after a specified time using `start_in`.
- **never:** Prevents the job from running.

## Q42. What is allow_failure in GitLab CI/CD?

`allow_failure` allows a job to fail without making the entire pipeline fail.

For example, if we have an optional linting or experimental testing job, we can allow it to fail without stopping the pipeline.

**Example:**

```yaml
lint:
  script:
    - npm run lint
  allow_failure: true
```

The pipeline can continue even if this job fails.

## Q43. What is needs and a DAG pipeline in GitLab?

`needs` is used to define dependencies between jobs.

Normally, GitLab waits for all jobs in the previous stage to finish before starting the next stage.

Using `needs`, a job can start as soon as its required jobs are completed, without waiting for every job in the previous stage.

This creates a **DAG (Directed Acyclic Graph)** pipeline.

**Why do we use it?**

It helps execute independent jobs in parallel and reduces the overall pipeline execution time.

## Q44. What are extends, include, and YAML anchors in GitLab?

These features help us reuse CI/CD configuration and avoid writing the same code multiple times.

1. **extends:** Allows a job to inherit configuration from another job, usually a hidden template job starting with a dot.

2. **include:** Allows us to import CI/CD configuration from another YAML file, project, or remote URL.

3. **YAML Anchors:** Allow us to reuse YAML sections using `&` and `*`.

**Example:**

```yaml
.default_template: &default_template
  image: alpine:latest

build:
  <<: *default_template
  script:
    - echo "Building application"
```

**Why do we use them?**

They make pipeline configuration cleaner, reusable, and easier to maintain.

## Q45. What are image and services in GitLab CI/CD?

- **image:** Defines the Docker image used to execute a CI/CD job.
- **services:** Starts additional containers alongside the job container.

**Example:**

```yaml
test:
  image: node:20
  services:
    - postgres:latest
  script:
    - npm test
```

Here, the job runs inside the Node.js container, while PostgreSQL runs as an additional service container.

Services are useful for integration testing with databases and other dependencies.

## Q46. What are Environments and Deployments in GitLab?

**Environment:** An environment represents a place where an application is deployed, such as development, staging, or production.

**Deployment:** A deployment represents the process and record of releasing an application to an environment.

GitLab tracks deployment history, environment URLs, and previous deployments. It also supports rollback workflows.

**Example:**

```yaml
deploy_prod:
  script:
    - ./deploy.sh
  environment:
    name: production
    url: https://example.com
  when: manual
```

Here, the job deploys the application to the production environment when manually triggered.

## Q47. What are Review Apps in GitLab?

Review Apps are temporary environments created automatically for individual Merge Requests.

They allow developers and reviewers to test application changes before merging them into the main branch.

**Example:** When a developer creates a Merge Request, GitLab can automatically deploy the changes to a temporary URL.

After the Merge Request is closed, the temporary environment can be removed using the `on_stop` configuration.

**Why do we use them?**

They help reviewers test changes in a real environment before merging the code.

## Q48. What can trigger a GitLab pipeline?

A GitLab pipeline can be triggered in different ways:

1. When a developer pushes code to a repository.
2. When a Merge Request is created or updated.
3. When a new Git tag is created.
4. Through a scheduled pipeline using cron.
5. Manually using the Run Pipeline option.
6. Through an API call.
7. Using a pipeline trigger token.
8. From another project's pipeline.
9. Through a webhook or other integration.

## Q49. What is workflow:rules in GitLab?

`workflow:rules` is used at the top level of `.gitlab-ci.yml` to control whether GitLab should create a pipeline or not.

It controls the complete pipeline, while normal job-level `rules` control individual jobs.

**Why do we use it?**

One common use is to avoid duplicate pipelines, such as running both branch and Merge Request pipelines for the same commit.

**Example:**

```yaml
workflow:
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH'
```

## Q50. What is the difference between Branch Pipeline and Merge Request Pipeline?

**Branch Pipeline:**
- Runs when code is pushed to a branch.
- Used to build and test changes in that branch.

**Merge Request Pipeline:**
- Runs for an open Merge Request.
- Can check code changes before merging.
- Can test the merged result depending on the pipeline configuration.

We can use `workflow:rules` to control which pipeline should run and avoid unnecessary duplicate pipelines.

## Q51. What are Parent-Child and Multi-Project Pipelines?

GitLab supports different ways to connect multiple pipelines.

**1. Parent-Child Pipeline:**

A parent pipeline starts another pipeline within the same project.

It is useful for dividing a large CI/CD configuration into smaller pipelines.

**Example:** In a monorepo, different child pipelines can handle different application modules.

**2. Multi-Project Pipeline:**

A pipeline in one project triggers a pipeline in another project.

**Example:** An application repository can trigger a deployment pipeline in a separate deployment repository.

## Q52. What are parallel and matrix jobs in GitLab?

These features allow us to run multiple copies of a job at the same time.

**Parallel:**

`parallel: 5` creates five copies of the same job that can run simultaneously.

**Matrix:**

`parallel:matrix` runs the same job with different combinations of variables.

**Example:** We can test an application using different Node.js versions, such as Node 18 and Node 20, on different operating systems.

**Why do we use them?**

They help reduce pipeline execution time and test applications across multiple environments.

## Q53. What are retry, timeout, interruptible, and resource_group in GitLab?

These are job configuration options used to control pipeline execution.

- **retry:** Automatically retries a failed job. For example, `retry: 2` allows up to two retries.
- **timeout:** Defines the maximum time a job can run. For example, `timeout: 30m`.
- **interruptible:** When set to `true`, allows older running pipelines to be cancelled when a newer pipeline starts, where supported by the pipeline configuration.
- **resource_group:** Ensures that jobs using the same resource group do not run at the same time.

**Example:** We can use `resource_group` to prevent two deployment jobs from deploying to production simultaneously.

## Q54. How do you check and debug a failing GitLab pipeline?

We can troubleshoot a failing pipeline using these steps:

1. Go to **CI/CD → Pipelines**.
2. Open the failed pipeline.
3. Click on the failed job.
4. Check the job logs and identify the exact error.
5. Verify CI/CD variables and configuration.
6. Try running the same commands locally or inside the same Docker image.
7. Use GitLab CI Lint to validate the YAML configuration.

We can also enable:

`CI_DEBUG_TRACE: "true"`

This provides more detailed job logs, but we should be careful because sensitive information may get exposed.

## Q55. What is CI Lint in GitLab?

CI Lint is a built-in GitLab tool used to validate the `.gitlab-ci.yml` file.

It checks the YAML syntax and CI/CD configuration before we commit or run the pipeline.

We can access it through:

**CI/CD → Editor → Validate**

**Why do we use it?**

It helps identify configuration and syntax errors before executing the pipeline.

## Q56. Write an example of a complete GitLab CI/CD pipeline.

Below is a simple pipeline with three stages: build, test, and deploy.

```yaml
stages:
  - build
  - test
  - deploy

build:
  stage: build
  image: node:20
  script:
    - npm ci
    - npm run build
  artifacts:
    paths:
      - dist/

test:
  stage: test
  image: node:20
  script:
    - npm test

deploy:
  stage: deploy
  script:
    - ./deploy.sh
  environment:
    name: production
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

**Pipeline Explanation:**

1. **Build Stage:** Installs dependencies and builds the application using Node.js.
2. **Test Stage:** Runs application tests to check whether everything is working correctly.
3. **Deploy Stage:** Deploys the application to the production environment only when changes are pushed to the main branch.

**Important Points:**
- The pipeline contains three stages: build, test, and deploy.
- Each stage runs after the previous stage succeeds.
- Build artifacts are stored and can be used by later jobs.
- Deployment runs only for the main branch.
