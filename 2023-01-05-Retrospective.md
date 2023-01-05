# 2023-01-05 Retrospective

## Agenda

1. Go over previous action items and update accordingly. 
2. Give the team a few minutes to provide any input on the four(4) panel questions.
3. Go over the four(4) panel questions with the team

### Date: 01-05-2023
### Participants:


### Previous Action Items:
✅ ❌

✅ **Caroline**: Investigate places other than Confluence to put retro pages

❌ **Caroline**: Shadow QA for next release

✅ Anybody who wants to learn more about minor release process - talk to Hussein Galal Abdelaziz Ahmed 

❌ **Chris**: Talk about scoping for future work at next Design Meeting

✅ **Caroline**: Create support matrix page on Confluence for William

✅ **Caroline**: Design calls prior (question) to an upstream minor release should be dedicated to discussing can/cannot upstreamable issues (1.26.0 should be next)


## Retrospective

### What did we do well?

- People kept up with the pace of rc's being cut (thank you to QA especially!)
- Did a good job handling community issues with grace
- Landed updatecli and dependabot automations for security
- Improved clomonitor ratings from 68 to 74 (has criteria that are adjacent to going from sandbox --> incubation)
- Great awareness on release process from the release team

### What should we have done better?

- Code freeze communications
- We forgot to backport testing changes

### What processes need to change?

- Backports: for testing and for features/bug fixes (ideally backports should be done before/on code freeze date, and don't mark something as done until backports are complete for an issue)
- One issue per backport
- Issues that apply to both rke2 and k3s

### What would you like to see in future iterations? 

- Backports into EOL branches, that may or may not be released? (1.22 is a good example of why we may want to start doing this)
- A new label in k3s for issues that will translate to rke2

Backports discussion...
- There needs to be better enforcement of new processes that we choose to move forward with. A new backport process would be a good opportunity to practice this.
- Have a weekly meeting to identify the issues that have backport needs, or aren't moving through the process appropriately


#### ⭐️ Shoutouts ⭐️
⭐️ MD and Manuel for continuous work on Windows development

⭐️ Hussein for K3s automation

⭐️ Brad for taking the wheel with 1.26 release stuff while Hussein was out

⭐️ Most of the team for taking time off during the holidays!

### Next Steps

- **Caroline**: Set up a meeting for issue review weekly on Mondays
- **Chris**: Talk about scoping for future work at next Design Meeting
- **Caroline**: Shadow QA for next release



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
|                               |Fix wharfie/go-containerregistry DNS failover timeout issue |Multicidr in k3s 1.26  |Finish RHEL 9 validations|
|                               |Add support for externally signing/renewing/rotating CA certs |Use k3s for flannel CI |Progress in rke2 e2e nightly automation|
|                               |Add support for ephemeral agent join tokens (kubeadm tokens with ttl) |dual-stack whereabouts |Progress in nightly report views|
|                               |Fix etcd snapshot configmap save race between nodes |few JIRA tickets      |Update amis and versions in Jenkins jobs|
|                               |Misc community/quality-of-life PRs |                       |Progress in rke2 service restart automation|
|                               |                                           |                       |Explore feasibility for Windows Airgap automation          |

### Issues bumped from previous releases

#### 1.23.16
[4023](https://github.com/k3s-io/k3s/issues/4023)

#### 1.24.10


#### 1.25.6


#### 1.26.1
