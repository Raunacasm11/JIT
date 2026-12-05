# JIT Security Testing Report

## 1. Executive Summary

Frontend unit tests and production build completed successfully. Lint
completed with warnings but no errors. `npm audit` reported five
high-severity vulnerabilities, with advisories affecting dependency
chains involving `js-yaml` and `undici`. Backend runtime testing was
blocked because Windows Application Control prevented compiled Python
native extensions from loading.

No exploitable application-level vulnerability was confirmed by the
checks completed. Overall coverage is partial because backend runtime
tests were not executed.

## 2. Results

  ------------------------------------------------------------------------
  Check                    Result                  Assessment
  ------------------------ ----------------------- -----------------------
  `npm test`               87/87 test files;       Pass
                           682/682 tests passed    

  `npm run lint`           0 errors; 110 warnings  Pass with warnings

  `npm run build`          Successful production   Pass
                           build; reported build   
                           time 4.64 seconds       

  `npm audit`              5 high-severity         Security finding
                           vulnerabilities;        
                           advisories involve      
                           `js-yaml` and `undici`  
                           dependency chains       

  `npm audit --omit=dev`   Failed with             Inconclusive
                           `ECONNRESET`            

  Backend startup          Blocked by Windows      Environment blocker
                           Application Control     
  ------------------------------------------------------------------------

## 3. Findings

### SEC-01 --- Advisories in `js-yaml` dependency chain

**Severity:** High, as reported by npm audit\
The audit reported published advisories affecting `js-yaml`, including
denial-of-service risks associated with YAML parsing/merge processing.

**Recommendation:** Trace the installed dependency path and update
through a compatible patched release. Rerun audit and regression tests.

### SEC-02 --- Advisories in `undici` dependency chain

**Severity:** High, as reported by npm audit\
The audit reported multiple advisories affecting `undici` versions in
the 7.x line, including denial-of-service and HTTP/client security
concerns.

**Recommendation:** Identify the parent dependency and update to a
compatible patched release. Rerun audit and regression tests.

### SEC-03 --- Backend runtime tests blocked

**Classification:** Environment blocker; not a confirmed product
vulnerability\
Backend initialization/startup failed when Windows Application Control
blocked compiled Python native extensions. Authentication, API,
database, and file-security runtime tests could not be performed.

**Recommendation:** Repeat the tests in an approved development
environment under the applicable security policy. Do not disable
endpoint protection or bypass application-control policy.

### SEC-04 --- Production-only audit inconclusive

`npm audit --omit=dev` failed with `ECONNRESET`, so the production-only
dependency audit did not complete.

**Recommendation:** Retry when the npm audit service is reachable. Do
not treat the network failure as a clean audit or a vulnerability.

## 4. Additional Observations

-   Lint reported 110 warnings and no errors.
-   The build emitted bundle-size and dynamic-import warnings; these are
    maintainability/performance observations, not confirmed security
    findings.
-   Test output included jsdom canvas-context warnings and a duplicate
    React key warning. These should be reviewed separately.

## 5. Coverage Limitations

Backend authentication, authorization, API, database, input-validation,
and file-security runtime testing remains unexecuted because the backend
could not start.

## 6. Conclusion

The frontend checks provide initial validation, but the project is not
fully security-tested. Priorities are dependency remediation, a
successful production-only audit, and backend runtime security testing
in an approved environment.
