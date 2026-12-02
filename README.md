# hw-26-bc-dr-manual
How to Build, Test, and Maintain Business Continuity and Disaster Recovery Across SUSE

This repository holds the instruction manual and supporting materials for building, testing, and maintaining Business Continuity and Disaster Recovery plans across SUSE style environments. The goal is not to publish one static central plan that goes out of date right after signing, because only the people who run build clusters, certification hardware, data centers, and business or support functions know their real dependencies. Instead, this manual gives teams a clear sequence to follow: set up ownership first, map assets and dependencies second, write location and functional plans third, test them on a recurring schedule, and verify underlying controls regularly.

What You Will Find Here

The main document in this repository is the instruction manual in DOCX format, covering governance and roles, asset classification across data centers from Location 1 (LOC1) to Location N (LOCN), local computer rooms and labs, global offices and endpoints, step by step plan building, crisis response and failback, deep dives for vulnerability and CVE handling, build and signing pipelines, and Common Criteria, FIPS, and hardening labs, plus the master calendar of tests and verifications.

How to Use This Manual During Hack Week

Start by reading Chapter 1 and Chapter 2 to see how continuity plugs into existing governance, role based ownership, succession depth, and security or privacy coordination. Then use Chapter 3 and Chapter 4 to scope assets, apply data classification, identify single points of failure, and draft location and functional plans. Chapter 5 shows how continuity and incident response connect from detection to controlled failback, Chapter 6 covers high stakes engineering constraints, and Chapter 7 sets out how we separate testing from ongoing verification.

Notes on Scope and Public Sharing

This repository uses generic placeholders such as <bcm team contact>, <security team contact>, <privacy team contact>, and <crisis comms contact>, refers to core data centers generically from Location 1 (LOC1) up to Location N (LOCN) without disclosing site counts or geographic locations, and avoids internal policy attachments marked as internal so the material remains safe to share in a repository.
