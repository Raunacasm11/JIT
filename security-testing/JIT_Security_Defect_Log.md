# JIT Security Defect Log

  ---------------------------------------------------------------------------------------------------------------
  ID         Title             Severity /       Evidence                 Assessment      Recommended   Status
                               classification                                            action        
  ---------- ----------------- ---------------- ------------------------ --------------- ------------- ----------
  SEC-01     `js-yaml`         High (npm audit) `npm audit` output       Published       Update to     Open
             dependency                                                  advisories      compatible    
             advisories                                                  affect the      patched       
                                                                         dependency      dependency;   
                                                                         chain; verify   rerun         
                                                                         installed       audit/tests   
                                                                         version and                   
                                                                         reachability                  

  SEC-02     `undici`          High (npm audit) `npm audit` output       Multiple        Update to     Open
             dependency                                                  advisories      compatible    
             advisories                                                  affect the      patched       
                                                                         dependency      dependency;   
                                                                         chain; verify   rerun         
                                                                         installed       audit/tests   
                                                                         version and                   
                                                                         reachability                  

  SEC-03     Backend startup   Environment      Backend startup errors   Prevented       Retest in an  Blocked
             blocked by        blocker; not a   and Code Integrity       runtime         approved      
             Windows           product defect   events                   testing; does   environment   
             Application       rating                                    not establish a               
             Control                                                     JIT                           
                                                                         vulnerability                 

  SEC-04     Production-only   Inconclusive     `npm audit --omit=dev`   Production      Retry when    Blocked
             audit did not                      returned `ECONNRESET`    dependency      network       
             complete                                                    exposure        service is    
                                                                         remains         reachable     
                                                                         unverified by                 
                                                                         this command                  
  ---------------------------------------------------------------------------------------------------------------

No exploitable application-level vulnerability was confirmed by the
completed checks. SEC-01 and SEC-02 are dependency findings; SEC-03 and
SEC-04 are testing blockers.
