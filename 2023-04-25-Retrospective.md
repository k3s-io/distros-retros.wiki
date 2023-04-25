# 2023-04-25 Retrospective

### Agenda

1. Go over previous action items and update accordingly. 
2. Give the team a few minutes to provide any input on the four(4) panel questions.
3. Go over the four(4) panel questions with the team

### Date: 04-25-2023
### Participants:


### Previous Action Items:
✅ ❌

❌ **Chris**: Talk about scoping for future work at next Design Meeting

✅ **Caroline**: Shadow QA for April release? Ask QA Captain

✅ **Team**: Document process for r2 releases (in Confluence)

❌ **Caroline**: Communicate with Sergey and Kinara about how we may be able to improve the KDM branch process

❌ **Team**: When QA'ing docs PRs - if there are actionable steps in the documentation, the new expectation is that the person approving the docs PR will run through those actionable steps themselves before approving

✅ **Caroline**: start posting regular updates in a Slack channel to notify all teams about code freeze, release updates, and release dates


## Retrospective

### What did we do well?

- New minors are going out pretty easy. rc1 (rke2) and rc2 (k3s) is a win.
- Code reviews, I had a ton of them and they didn't sit longer than a day or two, I appreciate this.
- We have a great/helpful onboarding documentation - Appreciate this as a new hire.

### What should we have done better?

-  Better testing surrounding the install-script - we should be able to test any changes before merging the PR (not after, as it currently stands)

### What processes need to change?

- How we handle KDM tracking issues (e.g. https://github.com/rancher/rancher/issues/41066 vs https://github.com/rancher/rancher/issues/39660)
  - We should plan to mimic what Max is already doing - i.e. the QA captain if Max is out should do this small validation step for each of the KDM tracking issues (e.g. https://github.com/rancher/rancher/issues/39660)
- install-script testing

### What would you like to see in future iterations? 

- A clear eta for thawed dates similar to our frozen dates, or an easy to find place which clearly states our status
  - Branch statuses in a Slack channel description? Or a pinned message.
- Dependabot needs to assign our group to PRs it generates
  - There's an issue for this that Matt is working
- RKE2-on-arm64 :)
 

#### ⭐️ Shoutouts ⭐️

⭐️ Johnatas for getting his first PR merged

⭐️ Derek for going through the pain of the 1.27 release adjustments

⭐️ Shylaja for being a great mentor to new people!

⭐️ Brian for mentoring new folks coming on!

⭐️ Derek for mentoring Ian and helping him with all of his questions


### Next Steps

- **QA Team**: revamp the install-script testing process
- **Caroline**: Talk to William about ARM64 implementation
- **Chris**: Talk about future work in next design discussion
- **Caroline**: Talk to Sergey and Kinara about KDM process changes
- **Team**: Subscribe to image-build repos for updatecli/dependabot PRs
- **Team**: When QA'ing docs PRs - if there are actionable steps in the documentation, the new expectation is that the person approving the docs PR will run through those actionable steps themselves before approving


#### Upcoming Releases (k3s)

|                 | Code Freeze | Release Date | Release Captain | QA Automation Captain | QA Release Captain |
|:---------------:|:-----------:|:------------:|:---------------:|:---------------------:|:------------------:|
| v1.27.1+k3s1    | Now         |  By 5/11/23  |  Derek          |       Shylaja         |        MD          |
| v1.24.14+k3s1   | 5/12/23     |  5/24/23     |  Brian          |       Shylaja         |        MD          |
| v1.25.10+k3s1   | 5/12/23     |  5/24/23     |  Brian          |       Shylaja         |        MD          |
| v1.26.5+k3s1    | 5/12/23     |  5/24/23     |  Brian          |       Shylaja         |        MD          |



#### Upcoming Releases (rke2)

|                 | Code Freeze | Release Date | Release Captain | QA Automation Captain | QA Release Captain |
|:---------------:|:-----------:|:------------:|:---------------:|:---------------------:|:------------------:|
| v1.27.1+rke2r1  | Now         |  By 5/11/23  |  Brad           |       Shylaja         |        MD          |
| v1.24.14+rke2r1 | 5/12/23     |  5/25/23     |  Hussein        |       Shylaja         |        MD          |
| v1.25.10+rke2r1 | 5/12/23     |  5/25/23     |  Hussein        |       Shylaja         |        MD          |
| v1.26.5+rke2r1  | 5/12/23     |  5/25/23     |  Hussein        |       Shylaja         |        MD          |



#### Goals this sprint

### Tooling (*Brian*)
* Extend and enhance the k3s release tooling
* Prepare ECM Distro Tools demo 
* Continue work on OpDom to be used for releases in June
* ARM64 support

### Customer Requests/Escalations (*Brad*)
* LTSS
* selinux RPM vs tarballs
* snapshots configmaps - needs docs
* one image bump due to CVE

### Testing and Docs (*Derek and Ian*)
* Expanding integration test coverage
* Bump vsphere

### Networking (*Roberto and Thomas*)
* Removing experimental status for sriov: hardware not available yet and it will most likely be handled by Edge BU

### QA (*Shylaja*)
* SLE Micro automation
* Update terraform versions


## Issues bumped from previous releases