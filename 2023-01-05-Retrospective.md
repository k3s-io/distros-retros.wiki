# 2023-01-05 Retrospective

### Agenda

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
- Team: Set aside a time to discuss Incident Response for r2 releases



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

## Issues bumped from previous releases

### 1.23.16
#### K3s
- [Node deleted from etcd cluster rejoins if it was the leader when using k3s service #4023](https://github.com/k3s-io/k3s/issues/4023)

#### RKE2
- [When starting rke2 server from command line selinux context is applied incorrectly #2893](https://github.com/rancher/rke2/milestone/135)
- [On SLES with rpm method and selinux in enforcing mode installation aborts while rke2-selinux rpm is installed #2898](https://github.com/rancher/rke2/issues/2898)
- [[Backport release-1.23] Revisit and document RKE2 static pod resource requests #3102](https://github.com/rancher/rke2/issues/3102)
- [[Release 1.23] Update cilium chart to support IPv6 only config #3066](https://github.com/rancher/rke2/issues/3066)
- [[release-1.23] Cannot join nodes back after cluster-reset when not restoring from snapshot #2857](https://github.com/rancher/rke2/issues/2857)

### 1.24.10
#### K3s
- ["Using Docker as the Container Runtime" documentation seems out of date #5910](https://github.com/k3s-io/k3s/issues/5910)
- [While running e2e test using Vagrantfile with hardened cluster, kube-apiserver arg should be set to server nodes only #5866](https://github.com/k3s-io/k3s/issues/5866)
- [Add Integration Test for all server/agent flags #6057](https://github.com/k3s-io/k3s/issues/6057)
- [[Epic] Integration/e2e test additions | September 2022 #6070](https://github.com/k3s-io/k3s/issues/6070)
- [Add E2E Test around private registry #6062](https://github.com/k3s-io/k3s/issues/6062)
- [Document changes to hardened environment on v1.23 and v1.24 #6293](https://github.com/k3s-io/k3s/issues/6293)

#### RKE2
- [Revisit and document RKE2 static pod resource requests #2885](https://github.com/rancher/rke2/issues/2885)
- [Add rke2 containerd or import sub commands #3171](https://github.com/rancher/rke2/issues/3171)
- [Update cilium chart to support IPv6 only config #3065](https://github.com/rancher/rke2/issues/3065)
- [Cannot join nodes back after cluster-reset when not restoring from snapshot #2991](https://github.com/rancher/rke2/issues/2991)
- [Include seccomp annotation on PSP on upgrade #3475](https://github.com/rancher/rke2/issues/3475)

### 1.25.6
#### K3s
- [Upgrading k3s leaves orphaned replicasets? #5056](https://github.com/k3s-io/k3s/issues/5056)
- [Expand Integration Test for Longhorn storage #6061](https://github.com/k3s-io/k3s/issues/6061)
- [k3s certificate rotate doesn't fully respect data_dir #6204](https://github.com/k3s-io/k3s/issues/6204)
- [Update nightly tests to run from commits on specified branches #6059](https://github.com/k3s-io/k3s/issues/6059)
- [Audit all k3s repositories to ensure the core team members get alerted to PRs #6515](https://github.com/k3s-io/k3s/issues/6515)
- [Add Integration Tests for individual server/agent flags #6056](https://github.com/k3s-io/k3s/issues/6056)
- [Validate RHEL 9 #6613](https://github.com/k3s-io/k3s/issues/6613)
- [Problem enabling proxy protocol on traefik using HelmChartConfig #6331](https://github.com/k3s-io/k3s/issues/6331)

#### RKE2
- [Validate v1.25.0 in rancher #3329](https://github.com/rancher/rke2/issues/3329)
- [SLE-BCI Image Audit #3564](https://github.com/rancher/rke2/issues/3564)
- [Audit all rke2 repositories to ensure the core team members get alerted to PRs #3565](https://github.com/rancher/rke2/issues/3565)
- [vSphere CSI chart does not allow enabling topology support #3468](https://github.com/rancher/rke2/issues/3468)

### 1.26.1
#### K3s
- [Stop using legacy iptables for svclb pods #6649](https://github.com/k3s-io/k3s/issues/6649)
- [[Epic] Remove Deprecated Flags from K3s #5940](https://github.com/k3s-io/k3s/issues/5940)
- [Database returns: Duplicate entry '2147483647' for key 'PRIMARY' #6176](https://github.com/k3s-io/k3s/issues/6176)
- [Test to modify the server time rolling update ca certificate, ca certificate can not be updated #5147](https://github.com/k3s-io/k3s/issues/5147)
- [Update k3s cluster creation automation for sle micro #6355](https://github.com/k3s-io/k3s/issues/6355)
- [Consolidate all flannel flags into one #6441](https://github.com/k3s-io/k3s/issues/6441)
- [Flannel using new CNI API to support Discontiguous Cluster CIDR #6443](https://github.com/k3s-io/k3s/issues/6443)
- [Consider including the snapshot controller + related resources as part of k3s #2865](https://github.com/k3s-io/k3s/issues/2865)

#### RKE2
- [etcd snapshot cleanup fails if node name changes #3714](https://github.com/rancher/rke2/issues/3714)
- [Bundle K8s Volume Snapshot feature dependencies #2563](https://github.com/rancher/rke2/issues/2563)
- [After Upgrading to 1.24.7, apply HelmChartConfig failed #3522](https://github.com/rancher/rke2/issues/3522)
- [Need to document steps for manual CA certificate generation / rotation #541](https://github.com/rancher/rke2/issues/541)
- [rke2-uninstall.ps1 ctr failed to dial timeout #3712](https://github.com/rancher/rke2/issues/3712)
- [Fix checksum warning when installing via local tarball #889](https://github.com/rancher/rke2/issues/889)
- [Etcd snapshots failing occasionally on ConfigMap update stage #3736](https://github.com/rancher/rke2/issues/3736)