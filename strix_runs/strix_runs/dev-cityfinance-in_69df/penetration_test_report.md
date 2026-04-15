# Security Penetration Test Report

**Generated:** 2026-04-13 11:54:38 UTC

# Executive Summary

An external penetration test of the City Finance development environment (dev.cityfinance.in) and associated subdomains identified multiple security weaknesses that, if exploited, could result in unauthorized access to sensitive municipal financial data, server-side request forgery (SSRF) attacks, and exposure of internal application architecture.

**Overall risk posture: Elevated.**

**Key findings:**
- Confirmed NoSQL injection vulnerability in the `/api/v1/state` endpoint allowing unauthorized query manipulation and potential data exfiltration from the MongoDB backend.
- Identified Insecure Direct Object Reference (IDOR) vulnerability in the `/api/v1/ulb/{id}` endpoint enabling unauthorized access to municipal data across Indian states.
- Discovered WordPress security misconfigurations including enabled XML-RPC with dangerous methods (pingback.ping, system.multicall) and directory listing on sensitive directories.
- Observed technology stack exposure (nginx/1.24.0, Node.js/Express, MongoDB) and CORS misconfiguration allowing cross-origin requests from any domain.

**Business impact:**
- Increased risk of unauthorized access to sensitive municipal financial data across 4,000+ Indian cities.
- Potential for DDoS amplification attacks via WordPress XML-RPC pingback functionality.
- Exposure of internal application architecture and database structure facilitating targeted attacks.
- Compromise of data integrity and confidentiality of government financial information.

**Remediation theme:**
Prioritize remediation of injection vulnerabilities and implement proper input validation across all API endpoints. Harden WordPress configuration and implement defense-in-depth controls for municipal data access. Follow with CORS policy tightening and technology stack obfuscation.

# Methodology

The assessment was conducted in accordance with the OWASP Web Security Testing Guide (WSTG) and aligned to industry-standard penetration testing methodology.

**Engagement details:**
- Assessment type: External penetration test (black-box with limited gray-box context)
- Target environment: Development/staging environment

**Scope (in-scope assets):**
- Primary web application: https://dev.cityfinance.in
- Associated subdomains: blog.cityfinance.in (WordPress), api.cityfinance.in, afs.cityfinance.in
- API endpoints: /api/v1/*, /v1/*

**High-level testing activities:**
- Reconnaissance and attack-surface mapping (subdomains, ports, technologies)
- Web application mapping and spidering (Angular application structure, endpoints, parameters)
- Directory and file fuzzing (hidden paths, sensitive files)
- API security testing (injection, IDOR, authentication bypass, rate limiting)
- WordPress security assessment (version enumeration, configuration review, vulnerability testing)
- Authentication and session management review (login mechanisms, session storage)
- Cross-origin resource sharing (CORS) policy evaluation

**Evidence handling and validation standard:**
Only validated issues with reproducible impact were treated as findings. Each finding was documented with clear reproduction steps and sufficient evidence to support remediation and verification testing.

# Technical Analysis

This section provides a consolidated view of the confirmed findings and observed risk patterns. Detailed reproduction steps and evidence are documented in the individual vulnerability reports.

**Severity model:**
Severity reflects a combination of exploitability and potential impact to confidentiality, integrity, and availability, considering realistic attacker capabilities.

**Confirmed findings:**

1) **NoSQL Injection in /api/v1/state Endpoint (Critical)**
The `/api/v1/state` API endpoint accepts MongoDB query operators directly in URL parameters without proper input validation. This allows attackers to manipulate database queries, potentially accessing unauthorized data or extracting database information. The vulnerability was confirmed using operators such as `$ne`, `$regex`, `$gt`, and `$where`.

2) **Insecure Direct Object Reference (IDOR) in /api/v1/ulb/{id} Endpoint (High)**
The municipal data endpoint `/api/v1/ulb/{id}` uses MongoDB ObjectIDs as direct object references without proper authorization checks. Attackers can enumerate and access Urban Local Body (ULB) data across different states by manipulating the ObjectID parameter, violating tenant isolation boundaries.

3) **WordPress XML-RPC Enabled with Dangerous Methods (High)**
The WordPress blog at blog.cityfinance.in has XML-RPC enabled with dangerous methods (`pingback.ping` and `system.multicall`) accessible. This creates potential for DDoS amplification attacks, brute force attack acceleration, and server-side request forgery (SSRF) via pingback functionality.

4) **Directory Listing Enabled on WordPress Sensitive Directories (Medium)**
Directory listing is enabled on `/wp-content/uploads/` and `/wp-includes/` directories, exposing internal file structure and potentially sensitive files. This information disclosure assists attackers in mapping the application architecture and identifying additional attack vectors.

5) **Technology Stack Exposure and CORS Misconfiguration (Low-Medium)**
The application exposes detailed technology stack information (nginx/1.24.0, Node.js/Express, MongoDB) in HTTP headers. CORS policy is configured with `Access-Control-Allow-Origin: *` for API endpoints, allowing cross-origin requests from any domain.

**Systemic themes and root causes:**
- Input validation appears inconsistent or missing across API endpoints, particularly for NoSQL query parameters.
- Authorization enforcement for municipal data access relies on client-side controls without server-side validation.
- WordPress security hardening appears incomplete with default dangerous configurations remaining enabled.
- Defense-in-depth controls (CORS policies, security headers, rate limiting) are applied unevenly or not at all.

# Recommendations

The following recommendations are prioritized by urgency and potential risk reduction.

**Immediate priority (Critical/High findings):**
These items address the most severe confirmed risks and should be prioritized for immediate remediation.

1. **Remediate NoSQL injection vulnerability**
   Implement strict input validation for all API parameters. Reject parameters containing MongoDB operators (`$`, `.`, `[`, `]`). Use parameterized queries or prepared statements. Consider using an Object-Document Mapper (ODM) like Mongoose with schema validation.

2. **Implement proper authorization for municipal data endpoints**
   Add server-side authorization checks to `/api/v1/ulb/{id}` and similar endpoints. Validate that the requesting user/entity has permission to access the requested municipal data. Consider implementing indirect object references instead of exposing MongoDB ObjectIDs directly.

3. **Harden WordPress configuration**
   Disable XML-RPC entirely or restrict dangerous methods (`pingback.ping`, `system.multicall`). Implement security plugins or server configuration to disable directory listing on sensitive directories. Regularly update WordPress core and plugins to latest versions.

4. **Add rate limiting and monitoring**
   Implement rate limiting on API endpoints, particularly those vulnerable to enumeration. Add logging and alerting for unusual query patterns, repeated authorization failures, and access to sensitive endpoints.

**Short-term priority (Medium findings):**
These items reduce residual risk and harden defensive controls.

5. **Implement comprehensive input validation**
   Apply consistent input validation across all application endpoints. Use allowlists for acceptable parameter names and values. Sanitize all user input before database interaction.

6. **Tighten CORS and security headers**
   Restrict CORS policies to specific trusted origins instead of wildcard (`*`). Implement security headers: `X-Content-Type-Options: nosniff`, `Content-Security-Policy`, `X-Frame-Options`. Remove technology-disclosing headers (`X-Powered-By`).

7. **Harden session management**
   Review session storage mechanisms (sessionStorage, localStorage). Implement secure session handling with proper expiration, rotation, and invalidation. Consider moving sensitive data from client-side storage to server-side sessions.

**Medium-term priority (Architectural improvements):**
These items strengthen defense-in-depth and improve security posture.

8. **Implement security testing in CI/CD pipeline**
   Add automated security testing (SAST, DAST) to development workflows. Conduct regular penetration tests and code reviews with security focus.

9. **Develop security awareness and training**
   Train developers on secure coding practices for Node.js/Express and MongoDB. Include NoSQL injection, IDOR, and authentication security in training curriculum.

10. **Implement Web Application Firewall (WAF)**
    Deploy a WAF with rules for NoSQL injection, IDOR patterns, and WordPress-specific attacks. Use cloud security services or reverse proxy solutions for additional protection.

**Retest and validation:**
Conduct a focused retest after remediation of immediate-priority items to verify the effectiveness of input validation, authorization enforcement, and WordPress hardening. Validate that no bypasses exist through alternative encoding or parameter manipulation. Repeat API security testing to confirm consistent protection across all endpoints.

