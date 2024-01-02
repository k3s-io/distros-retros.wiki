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
*


### What should we have done better?
*


### What processes need to change?

*


### What would you like to see in future iterations? 

**New:**


**Previously:**
* Rancher release automation

* Can we add tailscale to rke2? Is there a customer request for this?

* Add image scanning to OpDom, or take the results we already have and optimize them?

* Less patches to release! 
 

#### ⭐️ Shoutouts ⭐️

⭐️


### Next Steps



#### Upcoming Releases (k3s)

|                 | Code Freeze | Release Date | Release Captain | QA Automation Captain | QA Release Captain |
|:---------------:|:-----------:|:------------:|:---------------:|:---------------------:|:------------------:|
| v1.26.13+k3s1   | 01/12/24     |  01/25/24     |        |             |        |
| v1.27.10+k3s1   | 01/12/24     |  01/25/24     |        |             |        |
| v1.28.6+k3s1   | 01/12/24     |  01/25/24     |        |             |        |
| v1.29.1+k3s1   | 01/12/24     |  01/25/24     |        |             |        |



#### Upcoming Releases (rke2)

|                 | Code Freeze | Release Date | Release Captain | QA Automation Captain | QA Release Captain |
|:---------------:|:-----------:|:------------:|:---------------:|:---------------------:|:------------------:|
| v1.26.13+rke2r1   | 01/12/24     |  01/25/24     |      |             |        |
| v1.27.10+rke2r1   | 01/12/24     |  01/25/24     |      |             |        |
| v1.28.6+rke2r1   | 01/12/24     |  01/25/24     |      |             |        |
| v1.29.1+rke2r1   | 01/12/24     |  01/25/24     |      |             |        |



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