# IssueDesk Gradle pilot

This small project intentionally declares a vulnerable Log4j release so IssueDesk can test Gradle dependency scanning, GitHub alert import, and draft PR repair against a real GitHub dependency graph. It contains no application code and is not intended for deployment.

`build.gradle.kts` uses a literal direct Maven coordinate. GitHub Actions resolves its dependency graph using [Gradle's dependency-submission action](https://github.com/gradle/actions/blob/main/docs/dependency-submission.md). The repository starts without `gradle.lockfile` so IssueDesk's direct-manifest scan and static draft PR path can be exercised. A merged PR and an alert closure are recorded separately; neither would prove deployment.
