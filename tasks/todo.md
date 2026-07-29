# Version resume releases

- [x] Replace the mutable `latest` tag with immutable commit-based release tags.
- [x] Keep each new main-branch release marked as GitHub's latest release.
- [x] Verify workflow syntax and build the PDF.

## Review

YAML parses successfully. Tag generation produced `resume-ec2e74d` for the
current commit. `make` rebuilt `resume.pdf`. Shortened one Capdesk bullet to
eliminate its overfull-box warning.
