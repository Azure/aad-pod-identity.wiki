### Feature complete for requirements for the release.
* No known blocker bugs.
* CI/CD – UTs with good code coverage
* CI/CD – e2e tests with good code coverage.
* Peer code review
* Images in the right repositories (not individual docker accounts)
* Review of log messages to see if there are appropriate ones to figure out if we can efficiently debug customer issues quickly.
* Peer team bug bash
* Documentation sufficient for customers to run effectively (document any manual steps involved).
* Restart/Reboot scenarios handled deterministically.
* Customer feedback incorporation from previews with priority and bugs marked appropriately.


### Privacy
  * Review logs to check if any credentials or private information from being printed.

### Security
  * Ensure the RBAC rules are sufficiently restrictive.

### Dependent product enablement

  * Add as add-on to acs-engine
*   Ensure acs-engine images are coming from the right repositories.
*   Add as AKS add-on.