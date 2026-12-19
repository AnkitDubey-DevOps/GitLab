
# 7. Scenario-Based Questions (L2)

## Scenario 1: Production pipeline deploys twice at the same time and corrupts the release.

**Situation:** Two pipelines deploy to production simultaneously, causing conflicts and corrupting the release.

**Diagnosis:** Multiple pipelines are executing the same deployment job at the same time.

**Action:**
- Add `resource_group: production` to ensure only one deployment runs at a time.
- Configure `process_mode: oldest_first` so deployments are processed in order.
- Make sure deployment jobs are not marked as interruptible.
- Use Merge Trains to control changes going into the main branch.

**Prevention:**
- Configure a protected production environment.
- Enable deployment approvals so only authorized and approved changes reach production.

## Scenario 2: Security team asks to remove all long-lived AWS access keys from GitLab.

**Situation:** The security team wants to remove permanently stored AWS access keys from GitLab CI/CD variables.

**Diagnosis:** Long-lived access keys create a security risk because they can be leaked or misused.

**Action:**
1. Create an IAM OIDC Identity Provider for `gitlab.com` in AWS.
2. Create an IAM role with a trust policy that restricts access using the `sub` claim.

Example subject:

```text
project_path:group/app:ref_type:branch:ref:main
```

3. Configure `id_tokens` in the GitLab CI/CD job.
4. Use `assume-role-with-web-identity` to exchange the token for temporary AWS credentials.
5. Delete the old AWS access key variables from GitLab.
6. Verify authentication and AWS activity through CloudTrail.

**Prevention:**
- Use OIDC authentication instead of long-lived access keys.
- Temporary credentials expire automatically within a short period, reducing the risk of credential exposure.

## Scenario 3: Pipeline takes 50 minutes in a monorepo containing 200 services.

**Situation:** A large monorepo has around 200 services, and its CI/CD pipeline takes 50 minutes to complete.

**Diagnosis:** Too many unnecessary jobs are running, and the pipeline may not be using caching, parallel execution or runner resources efficiently.

**Action:**
- Split the pipeline into parent-child pipelines based on folders.
- Use `rules:changes` to run jobs only when relevant files change.
- Use `needs` to create a DAG pipeline and run independent jobs in parallel.
- Configure distributed caching with cache keys based on lockfiles.
- Use shallow clones with `GIT_DEPTH: 20`.
- Run tests in parallel.
- Cancel outdated pipelines using `auto_cancel`.
- Scale runners using an autoscaler.
- Track pipeline execution time through CI/CD Analytics.

**Prevention:**
- Continuously monitor pipeline execution time.
- Optimize slow jobs and cache usage.
- Scale runner capacity according to workload.

## Scenario 4: The main branch is broken even though every Merge Request pipeline was green.

**Situation:** Every Merge Request passed its pipeline, but after merging multiple changes, the main branch started failing.

**Diagnosis:** Individual Merge Requests were tested separately, but there were semantic conflicts when their changes were combined.

**Action:**
1. Enable Merged Results Pipelines to test changes together with the latest target branch.
2. Enable Merge Trains to test Merge Requests in the expected merge order.
3. Add a quick smoke test on the main branch.
4. Immediately revert the offending commit using `git revert`.
5. Fix the issue and merge the corrected changes.

**Prevention:**
- Use Merged Results Pipelines and Merge Trains.
- Ensure important tests pass before merging changes into main.

## Scenario 5: Kubernetes runner jobs randomly fail with OOMKilled and Pending errors.

**Situation:** CI/CD jobs running on Kubernetes runners sometimes fail with `OOMKilled` or remain in `Pending` state.

**Diagnosis:**

- **OOMKilled:** The container is using more memory than its configured limit.
- **Pending:** The Kubernetes cluster does not have enough resources to schedule the job pod.

**Action:**

For OOMKilled:
- Increase the `memory_limit` for the build container.
- Reduce test parallelism.
- For Java applications, adjust JVM memory settings such as `-Xmx`.

For Pending:
- Configure Cluster Autoscaler to add nodes when required.
- Set appropriate CPU and memory requests.
- Create a separate node pool for CI jobs using taints.

We can also configure retries:

```yaml
retry:
  max: 2
  when:
    - runner_system_failure
    - stuck_or_timeout_failure
```

**Prevention:**
- Monitor Kubernetes resource usage.
- Configure proper CPU and memory requests and limits.
- Maintain sufficient runner capacity.

## Scenario 6: Disk usage on the GitLab server has reached 95%.

**Situation:** The GitLab server disk is almost full, with usage reaching 95%.

**Diagnosis:** Storage may be growing because of artifacts, container images, backups, Git LFS files or logs.

**Action:**

First, identify which directories are consuming the most disk space:

```bash
du -sh /var/opt/gitlab/*
```

Then take the following actions:

- Expire old job artifacts.
- Configure Container Registry cleanup policies.
- Run Container Registry garbage collection.
- Remove old backups using the `backup_keep_time` setting.
- Rotate and clean up old logs.
- Move supported data to external object storage.
- Extend the disk volume if required.

**Prevention:**
- Configure disk usage alerts at 80%.
- Monitor storage growth regularly.
- Configure artifact expiration and registry cleanup policies.

## Scenario 7: Migrate 300 projects from Jenkins and GitHub to GitLab.

**Situation:** An organization wants to migrate around 300 projects from Jenkins and GitHub to GitLab.

**Diagnosis:** The migration involves repositories, users, CI/CD pipelines, secrets and project configurations.

**Action:**
1. Use GitLab importers for GitHub and Bitbucket, or group migration through direct transfer where supported.
2. Map existing users to GitLab users.
3. Convert Jenkinsfiles into `.gitlab-ci.yml` configurations.
4. Start with shared CI/CD templates and components to standardize pipelines.
5. Migrate secrets to GitLab CI/CD variables or HashiCorp Vault.
6. Run Jenkins and GitLab pipelines in parallel for a few sprints.
7. Migrate projects in phases, team by team.
8. Maintain a rollback plan in case migration issues occur.

**Prevention:**
- Migrate in controlled waves.
- Validate repositories, pipelines and permissions after each migration.
- Keep the old CI/CD setup available until the new setup is stable.

## Scenario 8: A developer's Personal Access Token (PAT) is leaked in a public repository.

**Situation:** A developer accidentally commits a Personal Access Token to a public Git repository.

**Diagnosis:** The exposed token could allow unauthorized access to GitLab resources based on its permissions.

**Action:**
1. Immediately revoke the leaked token from the user's profile or through an administrator.
2. Review audit events and API/Git logs to identify any suspicious activity.
3. Rotate other credentials or secrets that the token could access.
4. Check whether any unauthorized changes or access occurred.

**Prevention:**
- Configure token expiration and maximum token lifetime.
- Enable Secret Detection and push protection.
- Prefer Project Access Tokens with minimum required scopes.
- Avoid storing sensitive tokens in source code.

## Scenario 9: A GitLab instance upgrade failed halfway.

**Situation:** A GitLab upgrade failed during the process, leaving the instance in an unhealthy state.

**Diagnosis:** Possible reasons include upgrade path issues, failed database migrations or problems during reconfiguration.

**Action:**
1. Check GitLab logs and reconfiguration output.

```bash
gitlab-ctl tail
```

2. Check database migration status.

```bash
gitlab-rake db:migrate:status
```

3. Verify that the required GitLab upgrade path was followed.
4. If the issue cannot be recovered, restore the pre-upgrade VM snapshot or backup using the same GitLab version.
5. Test the upgrade again on a staging copy before retrying in production.

**Prevention:**
- Always take a VM snapshot and a GitLab backup before upgrading.
- Follow the official upgrade path.
- Test upgrades in staging before applying them to production.

## Scenario 10: Production deployment must be approved by Security and QA, and only tagged releases should be deployed.

**Situation:** The organization wants production deployments to happen only from release tags and requires approval from both Security and QA teams.

**Diagnosis:** Production deployment needs stricter access control and approval requirements.

**Action:**
1. Configure the pipeline to run production deployment only for tags matching `v*`.
2. Protect the release tags.
3. Configure the deployment job with `when: manual`.
4. Configure a protected production environment.
5. Set deployment approval rules requiring one Security member and one QA member.

Example:

```yaml
deploy-production:
  stage: deploy
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v.*/'
      when: manual
    - when: never
  environment:
    name: production
```

**Prevention:**
- Block branch-based production deployments.
- Allow only authorized users to create protected release tags.
- Enforce the required Security and QA approvals.

## Scenario 11: GitLab cache seems to be ignored, and every job reinstalls dependencies.

**Situation:** Every pipeline job downloads and installs dependencies again, even though caching is configured.

**Diagnosis:** Possible reasons include:

- Cache key changes on every run, for example, using `$CI_COMMIT_SHA`.
- Incorrect cache paths.
- Incorrect cache policy in the job responsible for creating the cache.
- Autoscaled runners do not share local cache.
- Cache is branch-specific, so new branches cannot find an existing cache.
- Cache directory is outside the project directory.

**Action:**
1. Check whether the cache key remains consistent.
2. Verify that the correct dependency paths are configured.
3. Check the cache policy of the job that creates the cache.
4. Configure shared S3 cache for autoscaled runners.
5. Add `fallback_keys` to reuse an older cache when the exact key is unavailable.
6. Make sure the cache path is inside the project directory.

**Prevention:**
- Use stable cache keys based on dependency lockfiles.
- Configure distributed caching for autoscaled runners.
- Monitor cache hits and misses.

## Scenario 12: Pipeline must run tests with PostgreSQL and Redis, then deploy only if coverage is at least 80%.

**Situation:** The application requires PostgreSQL and Redis for testing, and production deployment should happen only when code coverage is 80% or higher.

**Diagnosis:** The pipeline needs service containers for testing and a separate coverage validation before deployment.

**Action:**

1. Configure PostgreSQL and Redis as CI/CD services.

```yaml
test:
  services:
    - postgres:16
    - redis:7

  variables:
    POSTGRES_PASSWORD: "password"
```

2. Use the service hostnames `postgres` and `redis` in the application configuration.
3. Print the coverage result from the test command.
4. Configure GitLab coverage extraction:

```yaml
coverage: '/TOTAL.*\s(\d+)%/'
```

5. Create a separate gate job that fails if coverage is below 80%.
6. Make the deployment job depend on the gate job.

Alternatively, configure the coverage check approval rule where applicable.

**Prevention:**
- Keep coverage validation as a required pipeline condition.
- Ensure deployment cannot proceed when the coverage gate fails.

## Scenario 13: Two teams need different security scans, but the organization wants one central security policy.

**Situation:** Different teams require different security scans, but the organization wants security policies managed centrally.

**Diagnosis:** Managing separate security configurations manually across projects can lead to inconsistent security practices.

**Action:**
1. Create a central Security Policy Project.
2. Use Scan Execution Policies to enforce the mandatory security baseline across projects.
3. Allow teams to add additional scanners through reusable CI/CD components.
4. Use group-level compliance framework labels to target which projects should receive specific policies.

**Prevention:**
- Maintain mandatory security policies centrally.
- Allow teams to extend the baseline without removing required scans.
- Regularly review policy coverage across projects.

## Scenario 14: Git cloning is slow, and Gitaly CPU reaches 100% during peak CI hours.

**Situation:** During peak CI hours, GitLab cloning becomes slow and Gitaly CPU usage reaches 100%.

**Diagnosis:** Hundreds of CI jobs may be performing full repository clones simultaneously, putting heavy load on Gitaly.

**Action:**
- Configure `GIT_DEPTH` to reduce the amount of history downloaded.
- Use `GIT_STRATEGY: fetch` on persistent runners to reuse existing workspaces.
- Enable pack-objects cache.
- Use partial clone where appropriate.
- Reduce unnecessary concurrent pipelines.
- Scale Gitaly nodes to handle the increased workload.
- Use read distribution through Gitaly Cluster where supported.
- Consider using a local repository mirror.

**Prevention:**
- Optimize Git clone operations in CI/CD.
- Monitor Gitaly CPU and disk I/O.
- Scale repository storage infrastructure based on workload.

## Scenario 15: Developers should not be able to bypass security scans by editing .gitlab-ci.yml.

**Situation:** Developers can modify `.gitlab-ci.yml` and potentially remove security scanning jobs from their pipelines.

**Diagnosis:** Security scans are defined only in the project's CI/CD configuration, which developers can modify.

**Action:**
1. Configure a Pipeline Execution Policy or Compliance Pipeline.
2. Maintain mandatory security scan jobs in a centrally managed, locked project.
3. Use the policy to inject the required scan jobs into project pipelines.
4. Protect important branches.
5. Configure CODEOWNERS for `.gitlab-ci.yml` so changes require approval from authorized owners.

**Prevention:**
- Enforce mandatory scans through centrally managed security policies.
- Ensure developers cannot modify or remove the enforced security jobs.
- Allow developers to add their own jobs while keeping mandatory security checks in place.
