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

✅ **Caroline**: Set up a meeting for issue review weekly on Mondays

❌ **Chris**: Talk about scoping for future work at next Design Meeting

✅ **Caroline**: Shadow QA for next release

❌ Team: Set aside a time to discuss Incident Response for r2 releases


## Retrospective

### What did we do well?

- Released after a crazy February schedule!
- Tested a ton of issues
- QA team cohesiveness was awesome
- Reopening branches for possible r2s and being adaptable with that
- We released a new feature! **With documentation and tests**!
- RKE2 releases into KDM for 2.7.2 ahead of RKE1
- Better communication with other teams about code freeze
- Backporting process improved - less things were forgotten

### What should we have done better?

-  QA side: some way to look at issues ahead of time, so we can anticipate what's coming down the pipe (especially new features and enhancements)


### What processes need to change?

- When should a "documentation bug" block a release?
- KDM branch communications
- QA for documentation

Documentation bug discussion...
- Opinion: A documentation bug should almost never block a release
- Maybe when the documentation is new and for a new feature?
- In the past, we've never blocked a release on a documentation issue
- Important note: we can and do merge docs changes during code freeze, but if a new feature is released at the same time as an incorrect documentation, then this could potentially produce many "bugs" for users
- Possible solution: before merging release notes and unchecking release boxes - merge the docs changes and verify they're correct


### What would you like to see in future iterations? 

- No blocking releases based on documentation bugs
- Engage with upstream when we notice something is going wrong with releases
- Better KDM branch communications
- Improved QA process for docs changes
- Better cross-team communication about code freeze, release dates, releases, etc.


#### ⭐️ Shoutouts ⭐️
⭐️ Justin for helping multiple team members with necessary accesses to validate issues by setting them up with a Zerotier solution

⭐️ Esteban for getting his first automation PRs out in both k3s and rke2 AND helping validate multiple issues for the team during a hectic release schedule where he was meant to only have to focus on automation


⭐️ Fran for getting an enhancement PR out to simplify running our automation for rke2 within his first 5 weeks here

⭐️ MD, Justin, Bryan, and Esteban for outstanding teamwork during Feb patch validations while multiple members were on PTO, sick, blocked by ISP issues, etc.

⭐️ Derek for getting e2e drone testing landed!

⭐️ Matt for getting the droneignore stuff in

⭐️ Brooks, Luis, and Werner for their contributions to Opdom

⭐️ Brooks for a new Longhorn integration test!

### Next Steps

- **Chris**: Talk about scoping for future work at next Design Meeting
- **Caroline**: Shadow QA for April release? Ask QA Captain
- **Team**: Document process for r2 releases (in Confluence)
- **Caroline**: Communicate with Sergey and Kinara about how we may be able to improve the KDM branch process
- **Team**: When QA'ing docs PRs - if there are actionable steps in the documentation, the new expectation is that the person approving the docs PR will run through those actionable steps themselves before approving
- **Caroline**: start posting regular updates in a Slack channel to notify all teams about code freeze, release updates, and release dates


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
* SUC updates
* Some minor bug fixes

### Testing and Docs (*Derek*)
* Backporting E2E Drone work to release branches
* Rerunning K3s Resource Profiling with latest v1.26

### Networking (*Roberto and Thomas*)
* work on moving SR-IOV out of 'experimental' status

### QA (*Max*)
* Get March releases out
* More automation for patch release checks


## Issues bumped from previous releases