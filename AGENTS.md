# chumashquestions.org

Tests are `./gradlew test`.
Verification is `./gradlew check`.
Pull-request CI runs `./gradlew check` with `SITE_PUBLISHER_PRODUCTION=true`, after the Playwright cache.
Push and workflow_dispatch run `./gradlew test`, then the Pages job runs `generateSite`.

Keep new changelog notes under `## [Unreleased]`.
Leave the historical `## []` headings as they are.
This site does not use library SemVer headings.
