Manual QA Test Strategy

Approach
Risk based manual testing with exploratory sessions first, then a focused smoke suite.

Primary risk areas
RBAC and privilege escalation
Admin settings access control
Session handling and role change propagation
Data integrity on create update delete
Navigation and direct URL access

Test types
Smoke: critical admin flows
Functional: CRUD and table behavior
Negative: invalid inputs, boundaries, duplicates
RBAC: verify UI hiding plus actual access denial
Usability: discoverability, error messaging, empty states

Environment stability
Node version lock
This project uses Strapi with sqlite and native dependencies. Changing Node versions after installing dependencies can break the build.
Mitigation: .nvmrc pins Node major version to 20. If Node changes, delete node_modules and reinstall.