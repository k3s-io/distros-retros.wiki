# 2023-03-17 Retrospective

### Agenda

1. Please take the health check survey if you haven't already: https://teamhealthcheck.io/poll/answer/667e4br
2. Team health check results https://teamhealthcheck.io/poll/result/667e4br
2. Go over previous action items and update accordingly. 
3. Give the team a few minutes to provide any input on the four(4) panel questions.
4. Go over the four(4) panel questions with the team

### Date: 03-17-2023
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

- Released after a crazy February schedule!

### What should we have done better?

- 

### What processes need to change?

- When should a "documentation bug" block a release?

### What would you like to see in future iterations? 

- 


#### ⭐️ Shoutouts ⭐️
⭐️ Justin for helping multiple team members with necessary accesses to validate issues by setting them up with a Zerotier solution
⭐️ Esteban for getting his first automation PRs out in both k3s and rke2 AND helping validate multiple issues for the team during a hectic release schedule where he was meant to only have to focus on automation
⭐️ Fran for getting an enhancement PR out to simplify running our automation for rke2 within his first 5 weeks here
⭐️ MD, Justin, Bryan, and Esteban for outstanding teamwork during Feb patch validations while multiple members were on PTO, sick, blocked by ISP issues, etc.

### Next Steps

- **Caroline**: Set up a meeting for issue review weekly on Mondays
- **Chris**: Talk about scoping for future work at next Design Meeting
- **Caroline**: Shadow QA for next release
- Team: Set aside a time to discuss Incident Response for r2 releases



#### Upcoming Releases (k3s)

|               | Code Freeze | Release Date | Release Captain | QA Automation Captain | QA Release Captain |
|:-------------:|:-----------:|:------------:|:---------------:|:---------------------:|:------------------:|
| v1.24.12+k3s1 | 3/14/23     |  1/25/23     |  Brooks         |         Bryan         |        Justin       |
| v1.25.8+k3s1  | 3/14/23     |  1/25/23     |  Brooks         |         Bryan         |        Justin       |
| v1.26.3+k3s1  | 3/14/23     |  1/25/23     |  Brooks         |         Bryan         |        Justin       |



#### Upcoming Releases (rke2)

|               | Code Freeze | Release Date | Release Captain | QA Automation Captain | QA Release Captain |
|:-------------:|:-----------:|:------------:|:---------------:|:---------------------:|:------------------:|
| v1.24.12+rke2r1 | 3/14/23   |  1/26/23     |  Brian          |         Bryan         |        Justin       |
| v1.25.8+rke2r1  | 3/14/23   |  1/26/23     |  Brian          |         Bryan         |        Justin       |
| v1.26.3+rke2r1  | 3/14/23   |  1/26/23     |  Brian          |         Bryan         |        Justin       |



#### Goals this sprint

### Tooling (*Brian*)
* Prepping for ECM Distro Tools Demo (hopefully next week)
* OpDom UI and backend enhancements with a focus on usability by next month. Initial preview (for RKE2/K3s releases) in May.  
    * RBAC
    * QA Dashboard
    * K3s Release Steps integreeation
    * CLI Updates
* Team build out

### Customer Requests/Escalations (*Brad*)

### Testing and Docs (*Derek*)
* Backporting E2E Drone work to release branches
* Rerunning K3s Resource Profiling with latest v1.26

### Networking (*Roberto and Thomas*)
* work on moving SR-IOV out of 'experimental' status

### QA (*Max*)
* Get March releases out
* More automation for patch release checks


## Issues bumped from previous releases