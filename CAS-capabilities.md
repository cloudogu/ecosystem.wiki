# CAS capabilities in Cloudogu

| Tool  | CAS workflow | REST API u+p | REST token/API key | Single Sign Out | Groups* | User attributes |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Jenkins | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Redmine | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| SCM | ✓ | ✓ | - | ✓ | ✓ | ✓ |
| SonarQube | ✓ | ✓ | ✓ | × | ✓ | ✓ |
| Nexus | ✓ | ✓ | ✓ | ✓ | ✓ | × |
| UserMgt | ✓ | ✓ | - | ✓ | - | - |
| Cockpit |  |  |  |  |  |  |
Not working:
- Login to X, logout of X, Redmine & SonarQube not logged out
- Name & E-Mail configured in UserMgt are not imported to Nexus profile

*Group mappings don't always appear in the dogu, but their access rights do work.