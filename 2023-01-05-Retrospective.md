# 2023-01-05 Retrospective

## Agenda

1. Go over previous action items and update accordingly. 
2. Give the team a few minutes to provide any input on the four(4) panel questions.
3. Go over the four(4) panel questions with the team

### Date: 01-05-2023
### Participants:


### Previous Action Items:
✅ ❌

- **Caroline**: Investigate places other than Confluence to put retro pages
- **Caroline**: Shadow QA for next release
- Anybody who wants to learn more about minor release process - talk to Hussein Galal Abdelaziz Ahmed 
- **Chris**: Talk about scoping for future work at next Design Meeting
- **Caroline**: Create support matrix page on Confluence for William
- **Caroline**: Design calls prior (question) to an upstream minor release should be dedicated to discussing can/cannot upstreamable issues (1.26.0 should be next)


## Retrospective

| What did we do well? | What should we have done better? | What processes need to change? | What would you like to see in future iterations? |
|:--------------------:|:--------------------------------:|:------------------------------:|:------------------------------------------------:|
| -                    | -                                | -                              | -                                                |


#### ⭐️ Shoutouts ⭐️
- 

### Next Steps

- 


#### Upcoming Releases (k3s)

|               | Code Freeze | Release Date | Release Captain | QA Automation Captain | QA Release Captain |
|:-------------:|:-----------:|:------------:|:---------------:|:---------------------:|:------------------:|
| v1.23.16+k3s1 | 1/13/23     |  1/25/23     |  Brooks         |         MD            |        Bryan       |
| v1.24.10+k3s1 | 1/13/23     |  1/25/23     |  Brooks         |         MD            |        Bryan       |
| v1.25.6+k3s1  | 1/13/23     |  1/25/23     |  Brooks         |         MD            |        Bryan       |
| v1.26.1+k3s1  | 1/13/23     |  1/25/23     |  Brooks         |         MD            |        Bryan       |


#### Upcoming Releases (rke2)

|               | Code Freeze | Release Date | Release Captain | QA Automation Captain | QA Release Captain |
|:-------------:|:-----------:|:------------:|:---------------:|:---------------------:|:------------------:|
| v1.23.16+rke2r1 | 1/13/23   |  1/26/23     |  Brian          |         MD            |        Bryan       |
| v1.24.10+rke2r1 | 1/13/23   |  1/26/23     |  Brian          |         MD            |        Bryan       |
| v1.25.6+rke2r1  | 1/13/23   |  1/26/23     |  Brian          |         MD            |        Bryan       |
| v1.26.1+rke2r1  | 1/13/23   |  1/26/23     |  Brian          |         MD            |        Bryan       |


#### Goals this sprint

| Tooling (*Nikolai and Brian*) | Customer Requests/Escalations (*Brad*) | Networking (*Manuel*) | QA (*Max*)|
|:-----------------------------:|:-----------------------------------------:|:---------------------:|:---------:|
| Resolve k3s automation issues and enhancements observed during the December 2022 Release. Continue with  OpDom deploy focusing on using AWS BEanstalk and RDS. OpDom RKE2 Release steps / automation . Version utility work.                           |Update vsphere and harvester charts |                       |Submit 1.26 conformance results to cncf|
|                               |Fix wharfie/go-containerregistry DNS failover timeout issue |Multicidr in k3s 1.26  |Finish RHEL 8.7 and RHEL 9 validations|
|                               |Add support for externally signing/renewing/rotating CA certs |Use k3s for flannel CI |Progress in rke2 e2e nightly automation|
|                               |Add support for ephemeral agent join tokens (kubeadm tokens with ttl) |dual-stack whereabouts |Progress in nightly report views|
|                               |Fix etcd snapshot configmap save race between nodes |few JIRA tickets      |Update amis and versions in Jenkins jobs|
|                               |Misc community/quality-of-life PRs |                       |Progress in rke2 service restart automation|
|                               |                                           |                       |Explore feasibility for Windows Airgap automation          |
