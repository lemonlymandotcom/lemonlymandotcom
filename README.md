## Casey Shrader

Cyber Operations B.S. candidate at UMGC (December 2026), based in the Baltimore–Washington
corridor and heading toward a SOC or security analyst role. Studying for Security+.

I came to security from eight years of operations management — building a dealership parts
department from nothing, directing a transitional living program under HIPAA. I spent those years
watching process problems from the operator's seat, then went and learned to fix them. That's a
different starting point than a straight-line CS degree, and I think it's a useful one.

**What I'm building**

- **[security-automation-pipeline](https://github.com/lemonlymandotcom/security-automation-pipeline)** —
  an eight-stage security pipeline (~4,000 lines of Python) that collects logs from four operating
  systems, normalizes three formats into one schema, ships them to Splunk, runs rule-based and
  ML-driven detection, and orchestrates Nmap, Nessus and OWASP ZAP against Terraform-provisioned
  targets. My Cyber Operations capstone. The README includes an honest account of what I'd do
  differently and a security review of the code itself.

- **[BassAtlas](https://bassatlas.com)** — an event guide for Miami Music Week covering 250+ events
  and 1,000+ artists. Built and operated solo: Eleventy, Supabase, Vercel. I audited my own site
  and found a stored XSS chain in it — permissive row-level security policies plus unescaped
  database output plus a CSP that allowed inline script. Any one of those is survivable; together
  they're an exploit. Writing that up taught me more than the build did.

- **[quantix-streamlit](https://github.com/lemonlymandotcom/quantix-streamlit)** — parts demand
  forecasting from dealership DMS exports, built to solve a problem in my own job.

**Working with** Python · Splunk · Terraform · Docker · Linux · AWS · SQL

📍 Columbia, MD · open to relocation
🔗 [linkedin.com/in/casey-shrader](https://www.linkedin.com/in/casey-shrader/)
