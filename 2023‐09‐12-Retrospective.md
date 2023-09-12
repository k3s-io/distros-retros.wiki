# 2023-09-12 Retrospective

### Agenda

1. Go over previous action items and update accordingly. 
2. Give the team a few minutes to provide any input on the four(4) panel questions.
3. Go over the four(4) panel questions with the team

### Date: 09-12-2023

### Previous Action Items:
✅ ❌

✅ **QA Team**: revamp the install-script testing process

✅ **Caroline**: Create backport documentation on Confluence by next Design Discussion

❌ **Team**: Check for disconjunction between RKE2 and K3s docs and fix


## Retrospective

### What did we do well?

* Caught regressions before being released to users!
* Got new RCs out quickly
* Staying flexible with upstream changes
* Kept the Rancher Manager teams in the loop with all the changes
* PRs coming through for Rancher release automation stuff
* CVEs have diminished because of our new automation!
* We managed really close patch and minor release deadlines and got them both out in good time


### What should we have done better?

* Anticipating the 1.24 release
* KDM PRs/issues were left open
* Keep team better informed about KDM/RKE1 release dates


### What processes need to change?

* Check that the image promotion jobs have been deleted when a version is meant to go EOL & backport issues until a release goes by when the version is truly not released - officially EOL
* The QA release captain should be the one to validate the KDM issues (this should be on the release captain checklist)
* Build out a better CI for KDM to validate that everything needed is present
* KDM chaos...can we have our own separate branch for distros and not have to rely on hostbusters tell us which branches to merge to


### What would you like to see in future iterations? 

* Rancher release automation
* Can we add tailscale to rke2? Is there a customer request for this?
* Add image scanning to OpDom, or take the results we already have and optimize them?
* Less patches to release! 
 

#### ⭐️ Shoutouts ⭐️

⭐️ QA - Max and Shylaja for help with SeLinux issues!

⭐️ Bryan for his work on seLinux automation!

⭐️ Manuel for quick fix SRIOV issue to SRIOV nodes

⭐️ Whole QA team because everyone did such a good job at validations

⭐️ All devs to address regressions so quickly

⭐️ Release squad for all of their hardwork and progress on OpDom and distro-tools

⭐️ Max for taking time off and having the confidence to leave his team

⭐️ Chris for being a great manager and director!

⭐️ Max for setting everything up in Qase

⭐️ Shylaja for getting 1.28 conformance results submitted quickly


### Next Steps

**Team**: Check for disconjunction between RKE2 and K3s docs and fix

**QA Team**: Add the KDM issue validations to the release captain checklist

**Caroline**: Create an issue for KDM CI improvement

**Caroline**: Start adding KDM release date to release channels

**Caroline**: Bring up KDM branch changes in sync-up meeting with Sergey/RKE1 team

#### Upcoming Releases (k3s)

|                 | Code Freeze | Release Date | Release Captain | QA Automation Captain | QA Release Captain |
|:---------------:|:-----------:|:------------:|:---------------:|:---------------------:|:------------------:|
| v1.25.14+k3s1   | 9/08/23     |  9/21/23     |        |  Esteban            |  ERYN       |
| v1.26.9+k3s1    | 9/08/23     |  9/21/23     |        |  Esteban      |   ERYN   |
| v1.27.6+k3s1    | 9/08/23     |  9/21/23     |        |   Esteban   |   ERYN   |
| v1.28.2+k3s1    | 9/08/23     |  9/21/23     |        |   Esteban |  ERYN   |



#### Upcoming Releases (rke2)

|                 | Code Freeze | Release Date | Release Captain | QA Automation Captain | QA Release Captain |
|:---------------:|:-----------:|:------------:|:---------------:|:---------------------:|:------------------:|
| v1.25.14+rke2r1   | 9/08/23     |  9/21/23     | Brooks | Esteban             |  ERYN   |
| v1.26.9+rke2r1    | 9/08/23     |  9/21/23     | Brooks | Esteban             |  ERYN   |
| v1.27.6+rke2r1    | 9/08/23     |  9/21/23     | Brooks | Esteban             |  ERYN   |
| v1.28.2+rke2r1    | 9/08/23     |  9/21/23     | Brooks | Esteban             |  ERYN   |



#### Goals this sprint

### Tooling (*Brian*)
* Use OpDom for RKE2 release
* Complete most of the high priority items for Rancher release
* Work towards using OpDom for k3s release for next upstream release.

### Customer Requests/Escalations (*Brad*)
* Server token rotation
* etcd metadata stuff


### Testing and Docs (*Derek and Ian*)
* RKE2/K3s docs parity updates


### Networking (*Roberto, Manuel and Thomas*)
*

### QA (*Max*)
* Get releases completely validated and shipped by September 20th for both k3s and rke2
* Add new Jenkins jobs for each test package to speed up release testing

### Terraform (*Matt*)
* Hardening modules: SLES, RHEL
* Imaging Module: AWS
* Clustering module: AWS
* Server module: Azure
* Access module: Azure
* Node module: Azure
* Cluster module: Azure
* Imaging module: Azure

## Issues bumped from previous releases