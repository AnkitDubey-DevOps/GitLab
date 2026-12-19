
# 5. Administration, HA and Performance

## Q35. How does Gitaly work, and what is Gitaly Cluster (Praefect)?

**Gitaly** is a GitLab service that performs Git operations on repository data stored on disk. It communicates with GitLab through gRPC.

Repository storage can be configured in two ways:

- **Single Gitaly node:** All repository data is stored on one node.
- **Multiple storage shards:** Repository data is distributed across multiple storage locations.

**Gitaly Cluster:**

- Uses **Praefect** as a router in front of replicated Gitaly nodes.
- Uses PostgreSQL to track repository state.
- Provides automatic failover and read distribution.

A single Gitaly node is easier to manage. We use a Gitaly Cluster when high availability is required for Git repositories.

## Q36. What are GitLab Reference Architectures?

GitLab Reference Architectures are officially tested infrastructure layouts designed for different numbers of users.

GitLab provides reference architectures for:

- 1,000 users
- 2,000 users
- 3,000 users
- 5,000 users
- 10,000 users
- 25,000 users
- 50,000 users

**Small setup:**
- Can run on a single node.

**Medium and large setups:**

Different GitLab components are deployed on separate nodes to improve performance and availability.

Common components include:

- **Rails:** Puma and Sidekiq.
- **Database:** PostgreSQL with Patroni.
- **Redis:** Redis with Sentinel.
- **Repository storage:** Gitaly Cluster.
- **Load balancers:** Distribute incoming traffic.
- **Object storage:** Stores artifacts, uploads and other files.
- **Monitoring:** Monitors system health and performance.

## Q37. What is GitLab Geo?

GitLab Geo is a feature that allows us to configure read-only secondary GitLab sites that replicate data from the primary site.

It replicates:

- Git repositories.
- Database data.
- Files and other supported data.

**Main use cases:**

1. **Disaster Recovery:** If the primary site fails, we can promote a secondary site.
2. **Faster Git operations:** Teams located far from the primary site can clone repositories from a nearby secondary site.

GitLab Geo is a Premium feature.

## Q38. How do you perform Zero-Downtime Upgrades in GitLab?

Multi-node GitLab installations support zero-downtime upgrades for minor and patch versions when the upgrade process is followed correctly.

The upgrade process involves:

1. Upgrade the nodes in the required order, starting with Gitaly and then Rails and other components.
2. Run post-deployment migrations at the end.
3. Verify that all components are working correctly.

**Single-node installations** generally require a short maintenance outage during upgrades.

**Important upgrade practices:**

- Always use the GitLab Upgrade Path tool.
- Stop at the required intermediate versions.
- Check that background migrations are completed.
- Take a backup before upgrading.
- Test the upgrade on a staging environment first.

## Q39. What is a Large-Scale GitLab Backup Strategy?

The `gitlab-backup create` command can become slow when Git repositories and other data grow very large.

For large GitLab installations, we can use additional backup strategies:

- **Incremental backups:** Use `INCREMENTAL=yes` to reduce the amount of data copied.
- **Skip components:** Use `SKIP=` to exclude components when required.
- **Object storage:** Enable versioning on S3, GCS or other supported storage.
- **PostgreSQL backups:** Use Point-in-Time Recovery (PITR).
- **Gitaly storage:** Take filesystem or cloud snapshots of Gitaly volumes.
- **Geo:** Use GitLab Geo as a warm standby for disaster recovery.

**Important:** Regularly test backup restoration. An untested backup is only hope, not a reliable recovery plan.

## Q40. What is Object Storage in GitLab, and where is the data stored?

GitLab can use external object storage services such as:

- Amazon S3.
- Google Cloud Storage (GCS).
- Azure Blob Storage.

We can move the following data to object storage:

- Job artifacts.
- User uploads.
- Git LFS files.
- Packages.
- Container Registry data.
- CI/CD logs.

This can be configured using consolidated object storage settings.

**Benefits:**

- Reduces disk usage on GitLab application nodes.
- Makes storage management easier.
- Supports multi-node GitLab installations.

**Important:** Git repositories themselves remain on Gitaly storage, not object storage.

## Q41. How do you troubleshoot slow GitLab performance? Where do you look?

When GitLab becomes slow, I would check the performance of its major components.

**1. Sidekiq**

- Check whether the Sidekiq job queue is growing.
- Open `/admin/sidekiq`.
- Add more workers or investigate stuck jobs.

**2. Puma**

- Check Puma workers and threads.
- Monitor memory usage.

**3. PostgreSQL**

- Check slow database queries.
- Monitor database connections.
- Check PgBouncer connection management.
- Monitor vacuum operations.

**4. Gitaly**

- Check CPU and disk I/O usage.
- Investigate large repositories and frequent Git clones.
- Enable pack-objects cache.
- Use shallow clones in CI/CD where possible.

**5. Redis**

- Check Redis memory usage and performance.

**Useful troubleshooting tools and logs:**

- Prometheus and Grafana.
- `gitlab-ctl tail`
- `/var/log/gitlab/gitlab-rails/production_json.log`
- Correlation ID for tracking requests across services.
- `gitlab-rake gitlab:check`

## Q42. What Rails Console and Rake Tasks should you know in GitLab?

GitLab provides Rails Console and Rake tasks for administration and troubleshooting.

**Rails Console:**

```bash
sudo gitlab-rails console
```

It allows administrators to interact with GitLab application data.

**Important:** Be careful when using Rails Console because commands can directly affect production data.

**Useful Rake tasks:**

```bash
gitlab-rake gitlab:env:info
gitlab-rake gitlab:check
gitlab-rake gitlab:doctor:secrets
gitlab-rake gitlab:git:fsck
gitlab-rake gitlab:cleanup:orphan_job_artifact_files
gitlab-rake gitlab:backup:create
```

These commands are useful for:

- Checking GitLab environment information.
- Running health checks.
- Checking secrets and repository integrity.
- Cleaning up orphaned job artifact files.
- Creating backups.

Rails Console can also be used for administrative tasks such as unblocking users or resetting passwords.

## Q43. How do you configure Rate Limits and prevent abuse in GitLab?

Rate limits help protect a GitLab instance from excessive requests and misuse.

We can configure these settings from:

**Admin Area → Settings → Network**

Important configurations include:

- Web request rate limits.
- API rate limits.
- Git operation rate limits.
- Authentication rate limits.
- Maximum artifact size.
- Pipeline size and limits.
- Project import limits.

These settings help prevent excessive requests from scripts or users and protect the GitLab instance from unnecessary load.

## Q44. How do you manage Container Registry and Artifact Storage growth?

As GitLab usage increases, container images and job artifacts can consume a large amount of storage.

We can manage storage growth using the following methods:

**1. Container Registry Cleanup Policies**

Configure cleanup rules to:

- Keep only a specific number of tags.
- Remove images older than a defined number of days.
- Remove tags based on name patterns or regular expressions.

**2. Garbage Collection**

Run Container Registry garbage collection to remove unreferenced image data and reclaim disk space.

**3. Artifact Expiration**

Configure default `artifacts:expire_in` values at the instance level to automatically remove old artifacts.

**4. Keep Latest Artifact**

Configure the keep-latest-artifact setting carefully so that unnecessary artifacts are not retained.

**5. Usage Monitoring**

Monitor storage consumption using GitLab usage quotas and storage monitoring.

---

# 6. Advanced Git and Repository Management

## Q45. What is the difference between Squash, Rebase and Merge? When would you use each?

These are different ways to combine changes from branches.

**1. Squash**

- Combines multiple commits into a single commit.
- Keeps the Git history clean.
- Useful when we want one commit per feature.
- However, it hides the details of individual commits.

**2. Rebase / Fast-Forward**

- Keeps the Git history linear.
- Makes it easier to understand changes and use `git bisect`.
- Can make reverting changes easier.
- Useful when a clean and linear history is required.

**3. Merge Commit**

- Combines branches by creating a merge commit.
- Preserves the complete history of both branches.
- Useful for shared and long-running branches.

GitLab allows us to configure the preferred merge method in the project's Merge Request settings.

## Q46. How do you safely rewrite Git history to remove a large file or secret?

Sometimes a developer accidentally commits a large file or sensitive information such as an API key or password.

To remove it from Git history, we can use:

- `git filter-repo` (preferred approach).
- BFG Repo-Cleaner.

**General process:**

1. First, rotate or revoke any exposed secret.
2. Use `git filter-repo` or BFG to remove the file or secret from Git history.
3. Force-push the rewritten history to the remote repository.
4. Ask all developers to re-clone the repository because the Git history has changed.
5. In GitLab, use Repository Cleanup under Settings → Repository → Cleanup and garbage collection to clean up old repository objects.

**Important:** Rewriting history affects all developers working on that repository, so it should be planned carefully.

## Q47. What are the common strategies for managing a Monorepo?

A Monorepo stores multiple applications or services in a single Git repository.

To manage it efficiently, we can use:

- **rules:changes:** Runs jobs only when files in specific folders change.
- **Parent-child pipelines:** Creates separate pipelines for different folders or applications.
- **Sparse Checkout:** Checks out only the required directories.
- **Partial Clone:** Downloads Git objects when needed instead of downloading all file contents immediately.
- **GIT_DEPTH:** Uses shallow clones to reduce clone time.
- **CODEOWNERS:** Assigns code ownership to specific teams for different folders.
- **Path-based pipelines:** Runs only the required build and test jobs based on changed paths.

Example of partial clone:

```bash
git clone --filter=blob:none <repository-url>
```

**Important:** In large monorepos, many CI/CD clones can increase Gitaly CPU and disk I/O load. This should also be monitored.

## Q48. How do you improve Git performance in CI using GIT_STRATEGY, GIT_DEPTH, GIT_CLONE_PATH and submodules?

GitLab provides different variables to control how repositories are cloned and checked out during pipeline execution.

**1. GIT_STRATEGY**

Controls how GitLab gets the source code.

- `fetch`: Reuses an existing workspace and fetches new changes. It is faster but old workspace data may remain.
- `clone`: Creates a clean clone of the repository.
- `none`: Skips Git checkout. Useful for deploy-only jobs that do not need source code.
- `empty`: Creates an empty build directory without checking out the repository.

**2. GIT_DEPTH**

Controls how much Git history is downloaded.

Example:

```yaml
variables:
  GIT_DEPTH: "20"
```

This creates a shallow clone with limited history.

Use `GIT_DEPTH: 0` when the complete Git history is required, for example, when using `git describe` for versioning.

**3. GIT_CLONE_PATH**

Controls the directory where GitLab clones the repository.

**4. GIT_SUBMODULE_STRATEGY**

Controls how Git submodules are fetched.

For example:

- `recursive`: Fetches submodules recursively, including nested submodules.

These settings help reduce clone time and improve CI/CD performance.

## Q49. What is the difference between Git Hooks, GitLab Push Rules and Server Hooks?

These mechanisms are used to enforce Git repository rules.

**1. Client-Side Git Hooks**

- Run on the developer's local machine.
- Example: `pre-commit` hook.
- Can be skipped or bypassed by developers.
- Useful for local checks before committing.

**2. Server-Side Git Hooks**

- Run on the GitLab server when Git operations happen.
- In self-managed GitLab, they are managed by administrators.
- Useful for enforcing custom server-side rules.

**3. GitLab Push Rules**

- Managed through the GitLab UI.
- Can enforce rules such as commit message formats and signed commits.
- Provide a simpler way to configure repository restrictions.

**Best practice:** For mandatory quality checks, use CI/CD pipelines and required Merge Request approvals rather than relying only on client-side hooks.

## Q50. What are Signed Commits and Protected Tags?

**1. Signed Commits**

Signed commits help verify that a commit was created by someone who owns the corresponding signing key.

We can sign commits using GPG or SSH keys.

Example:

```bash
git commit -S -m "Add new feature"
```

After adding the public signing key to GitLab, GitLab can display a **Verified** badge for the commit.

We can also configure push rules to reject unsigned commits.

**2. Protected Tags**

Protected tags restrict who can create or push release tags.

For example, we can protect tags matching:

```text
v*
```

This ensures that only authorized users can create version or release tags.

## Q51. What is a Fork-Based Workflow, and how do Pipelines work for Forks?

A Fork-Based Workflow is commonly used when external contributors want to contribute to a project without having direct write access to the original repository.

**How it works:**

1. An external contributor creates a fork of the original repository.
2. They make changes in their fork.
3. They push the changes to their fork.
4. They create a Merge Request targeting the original project.
5. The project maintainers review and merge the changes.

**How pipelines work for forks:**

- By default, pipelines for forked projects run inside the fork using the fork's runners.
- The parent project can allow Merge Request pipelines from forks to run using the parent project's runners.
- However, protected variables are not exposed to fork pipelines, helping prevent sensitive information from being stolen.

This workflow allows external contributors to participate while maintaining security in the original project.
