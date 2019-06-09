1. Injection  
Mitigation:
  1. Filtering, Validating, Encoding and Escaping 
  2. Query Parameterisation
RealWorld Examples:
https://hackerone.com/reports/358570
https://hackerone.com/reports/273946


=======================================
2. Broken Authentication 
Mitigation:
  1. MFA
  2. Strong password or use of passphrases 
  3. Rate-Limit login attempts 
  4. Blacklist IPs
  5. Cross-reference passwords against common leaks for e.g. https://haveibeenpwned.com/
  6. Use server side session management 
 
RealWorld Examples 
  1. Uber failed to rate limit : https://hackerone.com/reports/281344
  2. Erroneous logic in Shopfiy's web app: https://hackerone.com/reports/270981
  
==================================================
3. Sensitive Data Exposure 
Mitigation:
  1. Identify all sensitive data and know where and how it is stored. 
  2. Do not store sensitive data where is no longer needed. 
  3. Data at rest is encrypted with strong algorithms using cryptographic keys generated using strong passwords 
  4. Data in transit uses TLS, perfect forward secrecy ciphers and http strict transport security.
  5. Store passwords using strong salted hashing functions. 
  
 RealWorld Examples 
  1. Login Form on Chaturbate usign http: https://hackerone.com/reports/386735
  2. Secure Flag on set for cookies : https://hackerone.com/reports/345166
  
 =================================================
 4. XML External Entities (XXE) 
 Mitigation:
  1. Disable XML external entity and DTD processing in XML prasers. 
  2. Use another data format such as JSON instead of XML.
  3. Avoid serialization of sensitive data. 
  4. Don't run old xml libraries or processors. 
  5. Avoid SOAP version <1.2
  6. Impose server side filtering on XML. 
  7. Perform static application security testing. 
 
 RealWorld Examples:
  1. https://hackerone.com/reports/248668
  2. https://hackerone.com/reports/347139
==========================================================  
5. Broken Authentication 
 Mitigation:
  1. Minimise CORS implementation. 
  2. Prevent web server directory listing and ensure file metadata and backed-up files are not accessible via server's 
  root directory.
  3. Impose rate limiting on API and controller access.
  4. invalidate access tokens when user logs out. 

 RealWorld Examples: 
  1. https://hackerone.com/reports/293470

===============================================
6. Security Miss-configuration