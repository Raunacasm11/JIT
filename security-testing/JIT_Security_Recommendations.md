# JIT Security Recommendations

## Priority 1 --- Address dependency advisories

1.  Review the full `npm audit` report and identify exact dependency
    paths for `js-yaml` and `undici`.

2.  Check for patched compatible releases in the direct or parent
    dependencies.

3.  Prefer compatible updates over `npm audit fix --force`, which may
    introduce breaking changes.

4.  After updating, run:

    ``` powershell
    npm ci
    npm audit
    npm test
    npm run lint
    npm run build
    ```

5.  Save the new audit and test outputs.

## Priority 2 --- Complete backend security tests

When the backend runs in an approved environment, test: -
Authentication, session handling, and logout - Authorization for
protected endpoints and resources - API input validation and malformed
requests - Database access boundaries and data isolation - File upload
validation, path traversal resistance, and access control -
Configuration and sensitive error handling

Do not mark these areas as passed until the tests have actually run.

## Priority 3 --- Retry production dependency audit

Retry `npm audit --omit=dev` when the npm audit service is reachable.
Record the command and complete output. An `ECONNRESET` result is
inconclusive.

## Priority 4 --- Review frontend warnings

-   Review and prioritize the 110 lint warnings.
-   Investigate the duplicate React key warning.
-   Review jsdom canvas warnings and whether a suitable test mock is
    needed.
-   Review large bundle/chunk and dynamic-import warnings for
    maintainability and performance.

## Priority 5 --- Improve ongoing assurance

-   Run dependency audits regularly and whenever dependencies change.
-   Add automated dependency scanning to CI.
-   Keep lockfiles committed and use reproducible installs.
-   Add backend security tests to CI once a supported test environment
    is available.
-   Retain audit reports, test reports, and remediation evidence.

## Environment safety

Windows Application Control blocked backend native extensions. Do not
disable endpoint protection or bypass application-control restrictions.
Use an approved environment or request authorized configuration from the
relevant administrator.
