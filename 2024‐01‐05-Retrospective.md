# 2024-01-05 Retrospective

### Agenda

1. Go over previous action items and update accordingly. 
2. Give the team a few minutes to provide any input on the four(4) panel questions.
3. Go over the four(4) panel questions with the team

### Date: 09-12-2023

### Previous Action Items:
✅ ❌

**Team**: Check for disconjunction between RKE2 and K3s docs and fix

**QA Team**: Add the KDM issue validations to the release captain checklist

**Caroline**: Create an issue for KDM CI improvement

**Caroline**: Start adding KDM release date to release channels

**Caroline**: Bring up KDM branch changes in sync-up meeting with Sergey/RKE1 team


## Retrospective

### What did we do well?
* Lots of smooth releases despite CI issues
* New minor out quickly
* Good control over work intake for the holiday period


### What should we have done better?
* Clarify CI failure process (what failures do we tolerate and/or ignore?)
* Which PRs need only one reviewer vs 2 or more?  
  https://github.com/k3s-io/k3s/blob/master/CONTRIBUTING.md#reviewing-addressing-feedback-and-merging
  > Generally, pull requests need two approvals from maintainers to be merged. One exception to this is when a PR is simply a "pull through" that is just updating a dependency from other Rancher-managed vendor packages or any minor third-party vendor update. In this case, only one approval is needed.
  
  *We also at some point agreed that we only need one approval for backports, but I'm not sure we documented this anywhere. The public docs for this are only in the k3s repo; we don't have an docs on contributing to RKE2 that cover any aspect of this process.*

* Filling out validation steps on the PR. Mostly important for newer or more complicated features, and just need the smoketest scenario.
  
  *Is it more painful to fill this out, or for QA to ping the dev with questions when stuck? If the latter, filling this out with a simple scenario should help to reduce the pings.*

### What processes need to change?
* Github PRs should reset the approvals on a PR if new commits are added forcing the PR submitter to get 2 reviews of the final changes 


* Github should be configured to prevent merging on PRs that don't have 2 reviews and only have a special override to do so by EM  
  *GH is set to require 1 approval because not all PRs require 2. If we're going to require 2 for all this should be agreed upon as a team.*

* Github should ignore approvals from anyone who has committed to the PR (ie self approval)

* Regardless of there are 2 reviews on a PR anyone who comments/requested changes needs to approve validating their requested changes have been satisfied


### What would you like to see in future iterations? 

**New:**
* Take a few minutes during standup to look at project boards -- talk about what is being worked on and what's in the queue both for dev and qa to see where we are with completing everything for a release.


**Previously:**
* Rancher release automation

* Can we add tailscale to rke2? Is there a customer request for this?

* Add image scanning to OpDom, or take the results we already have and optimize them?

* Less patches to release! 
 

#### ⭐️ Shoutouts ⭐️

⭐️ Shylaja for great captaining on December releases and getting conformance submitted for v1.29 before any other real k8s distros! 
⭐️ Full team for getting December releases out, including a new minor, quickly and with high quality during the holiday lull.


### Next Steps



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
*

### Customer Requests/Escalations (*Brad*)
* Modern containerd config structure
* Embedded registry mirror support
* Additional small fixes to etcd snapshots and member lifecycle tracking
* Figure out what's going on with static pods (if not fixed in January patches)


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