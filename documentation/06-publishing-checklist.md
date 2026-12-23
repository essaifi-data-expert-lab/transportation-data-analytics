# 06 --- Publishing and Security Checklist

Use this checklist before pushing the project to a public GitHub
repository.

## Data privacy

-   [ ] Confirm that customer and driver data is synthetic, anonymized,
    or explicitly approved for public release.
-   [ ] Review names, email addresses, phone numbers, domains, and other
    identifying attributes.
-   [ ] Review vehicle registration numbers and any other potentially
    sensitive identifiers.
-   [ ] Inspect cached data and local model files for confidential
    records.

## Credentials and configuration

-   [ ] Search for passwords, access tokens, API keys, client secrets,
    and connection strings.
-   [ ] Exclude private local settings and environment-specific
    configuration.
-   [ ] Do not commit Databricks credentials, personal access tokens, or
    private workspace details.
-   [ ] Confirm that the published project can be opened without
    exposing credentials.

## Project files

-   [ ] Include the `.pbip` file and its matching `.Report` and
    `.SemanticModel` folders.
-   [ ] Keep the PBIX deliverable only if it is safe and useful to
    publish.
-   [ ] Review `.gitignore` and remove temporary files and caches where
    appropriate.
-   [ ] Confirm that the PBIP project opens from its repository
    location.

## Documentation and screenshots

-   [ ] Add the final executive dashboard screenshot.
-   [ ] Add the model relationship screenshot.
-   [ ] Add a detailed dashboard screenshot.
-   [ ] Check screenshots for private data and connection details.
-   [ ] Verify all README links and image paths.

## Git review

-   [ ] Run `git status` and inspect all files staged for commit.
-   [ ] Review the diff before committing.
-   [ ] Avoid committing cache files or large temporary artifacts.
-   [ ] Push and verify the repository contents on GitHub.

A text-pattern scan is not a guarantee that a project contains no
secrets or private data. Review the actual data and files before public
release.
