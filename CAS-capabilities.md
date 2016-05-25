# CAS capabilities in Cloudogu

| Tool  | CAS workflow | REST API u+p | REST token/API key | Single Sign Out | Groups | User attributes |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Jenkins | ✓ |  |  |  |  |  |
| Redmine | ✓ | ✓ |  | × | ✓ |  |
| SCM | ✓ | ✓ |  |  |  |  |
| SonarQube | ✓ | ✓ |  | × |  |  |
| Nexus | ✓ | ✓ |  |  |  |  |
| UserMgt | ✓ | ✓ |  |  |  |  |
| Cockpit |  |  |  |  |  |  |
Not working:
- Login to UserMgt, logout of UserMgt, Redmine & SonarQube not logged out
- Login to Jenkins, logout of Jenkins, Redmine & SonarQube not logged out
- Login to Redmine, logout of Redmine, SonarQube not logged out
- Login to SCM, logout of SCM, Redmine & SonarQube not logged out
- Login to SonarQube, logout of SonarQube, Redmine not logged out
- Login to Nexus, logout of Nexus, Redmine & SonarQube not logged out