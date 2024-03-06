# 2024-03-04 Retrospective

### Agenda

1. Go over previous action items and update accordingly. 
2. Give the team a few minutes to provide any input on the four(4) panel questions.
3. Go over the four(4) panel questions with the team

### Date: 09-12-2023

### Previous Action Items:
✅ ❌

**QA Team**: Add the KDM issue validations to the release captain checklist 

**Caroline**: Check on Jake's PR that handles KDM CI improvement and add issue

**Chris**: Discuss with Paul about the potential for our team to manage the k3s infrastructure

**Caroline**: Write up the one vs two reviewers policy for PRs

**Caroline**: Look into switching from tracking in issues to tracking in PRs

**Chris**: Github PRs should reset the approvals on a PR if new commits are added forcing the PR submitter to get 2 reviews of the final changes

**Chris**: Github - Hard rule for two reviewers on master branch, and minimum one reviewer on all others

**Chris**: Github - Should ignore approvals from anyone who has committed to the PR (ie self approval)


## Retrospective

### What did we do well?

* KDM testing caught something


### What should we have done better?

* Our own testing should have caught this

### What processes need to change?

* 


### What would you like to see in future iterations? 

**Previously:**
* Take a few minutes during standup to look at project boards -- talk about what is being worked on and what's in the queue both for dev and qa to see where we are with completing everything for a release

* Kine on RKE2!

* Can we add tailscale to rke2? Is there a customer request for this?

* Kim coming back? (need product feedback - Jacob was the original author)

* Way to package RPMs so you could install with local repo - tarball RPM install
 

#### ⭐️ Shoutouts ⭐️

⭐️ Shylaja for numerous issues found during testing and very thorough validations and debugging


### Next Steps



#### Upcoming Releases (k3s)

|                 | Code Freeze | Release Date | Release Captain | QA Automation Captain | QA Release Captain |
|:---------------:|:-----------:|:------------:|:---------------:|:---------------------:|:------------------:|
| v1.26.15+k3s1?  | 03/08/24     |  03/21/24   |                 |           |                  |
| v1.27.12+k3s1   | 03/08/24     |  03/21/24   |                 |           |                  |
| v1.28.8+k3s1    | 03/08/24     |  03/21/24   |                 |           |                  |
| v1.29.3+k3s1    | 03/08/24     |  03/21/24   |                 |           |                  |



#### Upcoming Releases (rke2)

|                 | Code Freeze | Release Date | Release Captain | QA Automation Captain | QA Release Captain |
|:---------------:|:-----------:|:------------:|:---------------:|:---------------------:|:------------------:|
| v1.26.15+rke2r1?| 03/08/24     |  03/21/24   |                 |   Fran    |   ERYN               |
| v1.27.12+rke2r1 | 03/08/24     |  03/21/24   |                 |   Fran    |   ERYN            |
| v1.28.8+rke2r1  | 03/08/24     |  03/21/24   |                 |   Fran    |   ERYN          |
| v1.29.3+rke2r1  | 03/08/24     |  03/21/24   |                 |   Fran    |   ERYN         |



#### Goals this sprint

### Release Team (*Brian*)
* 

### Customer Requests/Escalations (*Brad*)
* 

### Testing and Docs (*Derek*)
* 

### Networking (*Roberto, Manuel and Thomas*)
* 

### QA (*Max*)
* RKE1 --> RKE2 migration using Velero
* vSphere validations (rke2)
* Get patch releases out 
* Add some automation (cluster-reset, node upgrade via replacement)

### Terraform (*Matt*)
* 

## Issues bumped from previous releases