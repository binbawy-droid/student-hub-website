# Student Hub Website — product readiness review

## Current status: learning-discovery prototype

The website now provides a responsive student learning-discovery experience, a starter course catalogue, links to established open-learning providers, four practical skill pathways, and browser-local study tools.

## Implemented in this branch

- Search and filter a curated starter catalogue by topic and level.
- Save course links in the current browser.
- Browse provider-hosted open textbooks and course materials.
- Explore software development, defensive cybersecurity, AI/data and career pathways.
- Create local study sessions, notes and a simple knowledge-check quiz.
- Responsive layout, keyboard-operable controls and reduced-motion support.
- Documentation describing content licensing and privacy limitations.

## Not yet implemented

- Student registration, authentication or account recovery.
- Cloud database, synced student profiles or cross-device progress.
- AI tutor, instructor/admin workspace, course authoring or moderation.
- Verified certificates, grading, assignment submissions or institutional integrations.
- Automated content ingestion or a 3,000-course catalogue.
- Production security headers, CSP, monitoring and end-to-end test coverage.

## Required before production student accounts

1. Define the data inventory, lawful purpose, consent, retention and deletion process.
2. Implement secure authentication, role-based authorisation and server-side validation.
3. Add database access policies, rate limits, abuse controls, backups and audit logging.
4. Review applicable Ugandan privacy and child-safeguarding requirements before collecting learner data.
5. Add accessibility, mobile, browser, link and security testing.
6. Verify every provider link, course availability, certificate claims and reuse licence.
7. Configure a real support contact and incident-response process.

## Content integrity

Student Hub links to third-party providers; it does not mirror their copyrighted materials. Course availability, price, certificates and licensing are determined by each provider. The displayed course list is a curated starter set, not a claim of thousands of hosted courses.

## Deployment

This branch has not been merged or deployed. Production URLs and authentication settings have not been changed.
