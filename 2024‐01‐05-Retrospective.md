# 2024-01-05 Retrospective

### Agenda

1. Go over previous action items and update accordingly. 
2. Give the team a few minutes to provide any input on the four(4) panel questions.
3. Go over the four(4) panel questions with the team

### Date: 09-12-2023

### Previous Action Items:
✅ ❌

✅ **Team**: Check for incongruence between RKE2 and K3s docs and fix

❌ **QA Team**: Add the KDM issue validations to the release captain checklist

❌ **Caroline**: Create an issue for KDM CI improvement

✅ **Caroline**: Start adding KDM release date to release channels

✅ **Caroline**: Bring up KDM branch changes in sync-up meeting with Sergey/RKE1 team


## Retrospective

### What did we do well?

* Lots of smooth releases despite CI issues
* New minor out quickly
* Good control over work intake for the holiday period
* Less issues missed for backports 
* Communication has been very good between dev, QA, and outside teams


### What should we have done better?

* Clarify CI failure process (what failures do we tolerate and/or ignore?)
  - Have not re-enabled s390x on rke2 and it's killed on k3s
  - ARMhf builds: we can take it off the support matrix and we can allow ARM CI failures and shouldn't block a release on it

* Which PRs need only one reviewer vs 2 or more?  
  https://github.com/k3s-io/k3s/blob/master/CONTRIBUTING.md#reviewing-addressing-feedback-and-merging
  - Generally, pull requests need two approvals from maintainers to be merged. One exception to this is when a PR is simply a "pull through" that is just updating a dependency from other Rancher-managed vendor packages or any minor third-party vendor update. In this case, only one approval is needed.
  - We also at some point agreed that we only need one approval for backports, but I'm not sure we documented this anywhere. The public docs for this are only in the k3s repo; we don't have an docs on contributing to RKE2 that cover any aspect of this process.*
  - golang bumps, packaged component bumps, and backports
  - two reviews on version bumps

* Filling out validation steps on the PR (issue is preferable). Mostly important for newer or more complicated features, and just need the smoketest scenario.
  
  *Is it more painful to fill this out, or for QA to ping the dev with questions when stuck? If the latter, filling this out with a simple scenario should help to reduce the pings.*

### What processes need to change?

* Create a plan for CI failures
  - Specifically if the problem is outside of our control (e.g. originates from EIO or a separate team)
  - One idea: force EIO to fix the problem that originates from their changes
  - Alerting / canary
  - Not relying on EIO for k3s infrastructure support
  - Stop using Drone? --> This is a potential plan
  - Use Terraform to deploy resources in AWS for testing infra

* QA Validation steps in PRs
  - Devs should put validations steps in the issue for QA (**_use the issue template_**)
  - Should we switch to tracking in PRs?
  - For user PRs: whichever dev is assigned will help with this or ascertain validation steps from the user

* Github PRs should reset the approvals on a PR if new commits are added forcing the PR submitter to get 2 reviews of the final changes
  - Could create more churn
  - Sometimes only one reviewer requests changes 

* Github should be configured to prevent merging on PRs that don't have 2 reviews and only have a special override to do so by EM  
  *GH is set to require 1 approval because not all PRs require 2. If we're going to require 2 for all this should be agreed upon as a team.*
  - Can we do per branch?
  - Hard rule for two reviewers on master branch, and minimum one reviewer on all others

* Github should ignore approvals from anyone who has committed to the PR (ie self approval)

* Regardless of if there are 2 reviews on a PR anyone who comments/requested changes needs to approve validating their requested changes have been satisfied


### What would you like to see in future iterations? 

**New:**
* Take a few minutes during standup to look at project boards -- talk about what is being worked on and what's in the queue both for dev and qa to see where we are with completing everything for a release

* Kine on RKE2!

* Can we add tailscale to rke2? Is there a customer request for this?

* Kim coming back? (need product feedback - Jacob was the original author)

* Way to package RPMs so you could install with local repo - tarball RPM install


**Previously:**
* Rancher release automation

* Can we add tailscale to rke2? Is there a customer request for this?

* Add image scanning to OpDom, or take the results we already have and optimize them?

* Less patches to release! 
 

#### ⭐️ Shoutouts ⭐️

⭐️ Shylaja for great captaining on December releases and getting conformance submitted for v1.29 before any other real k8s distros! 
⭐️ Full team for getting December releases out, including a new minor, quickly and with high quality during the holiday lull.


### Next Steps

**QA Team**: Add the KDM issue validations to the release captain checklist

**Caroline**: Check on Jake's PR that handles KDM CI improvement and add issue

**Chris**: Discuss with Paul about the potential for our team to manage the k3s infrastructure

**Caroline**: Write up the one vs two reviewers policy for PRs

**Caroline**: Look into switching from tracking in issues to tracking in PRs

**Chris**: Github PRs should reset the approvals on a PR if new commits are added forcing the PR submitter to get 2 reviews of the final changes

**Chris**: Github - Hard rule for two reviewers on master branch, and minimum one reviewer on all others

**Chris**: Github - Should ignore approvals from anyone who has committed to the PR (ie self approval)




#### Upcoming Releases (k3s)

|                 | Code Freeze | Release Date | Release Captain | QA Automation Captain | QA Release Captain |
|:---------------:|:-----------:|:------------:|:---------------:|:---------------------:|:------------------:|
| v1.26.13+k3s1   | 01/12/24     |  01/25/24     |        |    Shylaja         |   Justin   |
| v1.27.10+k3s1   | 01/12/24     |  01/25/24     |        |  Shylaja     |  Justin |
| v1.28.6+k3s1   | 01/12/24     |  01/25/24     |        |    Shylaja    |  Justin   |
| v1.29.1+k3s1   | 01/12/24     |  01/25/24     |        |   Shylaja    | Justin  |



#### Upcoming Releases (rke2)

|                 | Code Freeze | Release Date | Release Captain | QA Automation Captain | QA Release Captain |
|:---------------:|:-----------:|:------------:|:---------------:|:---------------------:|:------------------:|
| v1.26.13+rke2r1   | 01/12/24     |  01/25/24     |      |    Shylaja   |  Justin |
| v1.27.10+rke2r1   | 01/12/24     |  01/25/24     |      |   Shylaja   | Justin  |
| v1.28.6+rke2r1   | 01/12/24     |  01/25/24     |      |   Shylaja | Justin  |
| v1.29.1+rke2r1   | 01/12/24     |  01/25/24     |      |   Shylaja   |  Justin |



#### Goals this sprint

### Tooling (*Brian*)
* N/a

### Customer Requests/Escalations (*Brad*)
* Modern containerd config structure
* Embedded registry mirror support
* Additional small fixes to etcd snapshots and member lifecycle tracking
* Figure out what's going on with static pods (if not fixed in January patches)
* selinux escalation

### Testing and Docs (*Derek*)
* 

### Networking (*Roberto, Manuel and Thomas*)
* RKE2-flannel and windows (https://github.com/rancher/rke2/pull/5145)
* CNI update
* CNI image-build update automation
* Cilium ARM64

### QA (*Max*)
* Final approval and merge of dualstack/ipv6 automation
* Validate all the things in a timely manner -- this is a bigger release since Dec. was light so mostly focused on issue validation this time around.

### Terraform (*Matt*)
* Demo live example, showing how CI can securely run terraform without external resources

## Issues bumped from previous releases