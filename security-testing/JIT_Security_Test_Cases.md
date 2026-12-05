# JIT Security Test Cases

  --------------------------------------------------------------------------------------------------
  ID          Test area        Procedure                Expected       Actual result     Status
                                                        result                           
  ----------- ---------------- ------------------------ -------------- ----------------- -----------
  TC-01       Frontend unit    `npm test`               Tests pass     87/87 files and   Pass
              tests                                                    682/682 tests     
                                                                       passed            

  TC-02       Lint             `npm run lint`           No lint errors 0 errors, 110     Pass with
                                                                       warnings          warnings

  TC-03       Build and        `npm run build`          Production     Build succeeded;  Pass
              TypeScript                                build          `tsc -b` included 
                                                        completes                        

  TC-04       Dependency audit `npm audit`              No known       5 high-severity   Finding
                                                        vulnerable     vulnerabilities   
                                                        dependencies   reported;         
                                                                       advisories        
                                                                       involve `js-yaml` 
                                                                       and `undici`      
                                                                       dependency chains 

  TC-05       Production       `npm audit --omit=dev`   Audit          `ECONNRESET`;     Blocked
              dependency audit                          completes      result            
                                                                       inconclusive      

  TC-06       Backend startup  Initialize catalog and   Backend starts Windows           Blocked
                               start backend                           Application       
                                                                       Control blocked   
                                                                       compiled Python   
                                                                       native extensions 

  TC-07       Authentication   Test login, sessions,    Only           Not executed;     Not tested
                               and protected resources  authorized     backend           
                                                        users gain     unavailable       
                                                        access                           

  TC-08       API security     Test authorization and   Requests are   Not executed;     Not tested
                               malformed/invalid        validated and  backend           
                               requests                 access         unavailable       
                                                        controlled                       

  TC-09       Database         Test database access and Data access is Not executed;     Not tested
              security         data boundaries          properly       backend           
                                                        controlled     unavailable       

  TC-10       File security    Test uploads, path       Files are      Not executed;     Not tested
                               handling, and access     safely handled backend           
                               control                                 unavailable       
  --------------------------------------------------------------------------------------------------

Passing frontend tests does not prove the application is free of
vulnerabilities. A separate `npm run typecheck` command is not claimed;
TypeScript compilation ran as part of `npm run build`.
