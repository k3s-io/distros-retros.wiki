# 2023-07-11 Retrospective

### Agenda

1. Go over previous action items and update accordingly. 
2. Give the team a few minutes to provide any input on the four(4) panel questions.
3. Go over the four(4) panel questions with the team

### Date: 07-11-2023
### Participants:


### Previous Action Items:
✅ ❌

❌ **QA Team**: revamp the install-script testing process

✅ **Caroline**: Talk to William about ARM64 implementation

❌ **Chris**: Talk about future work in next design discussion

❌ **Caroline**: Talk to Sergey and Kinara about KDM process changes

✅ **Team**: Subscribe to image-build repos for updatecli/dependabot PRs

✅ **Team**: When QA'ing docs PRs - if there are actionable steps in the documentation, the new expectation is that the person approving the docs PR will run through those actionable steps themselves before approving


## Retrospective

### What did we do well?

- No R2 releases in several months
- K3s went under 100 issues (back up now)
- Releases have just been pretty smooth for a few cycles
- Tailscale and ARM64 integrations were relatively smooth
- Communication within the team was good

### What should we have done better?

- Backports! (lets talk about them :) )
- Code freeze: we should respect the dates we set

### What processes need to change?

- Automation around backport PRs and issues 

### What would you like to see in future iterations? 

- Docs improvements around rke2 and k3s config/cli options
- Automation for testing rke2/k3s and selinux
- More k3k work

 

#### ⭐️ Shoutouts ⭐️

⭐️ Manuel for tailscale integrations

⭐️ Brian for ARM64 work

⭐️ Matt for addressing tier 1 CVEs in RKE2 AND following upstream timelines and updates!

⭐️ Whole QA team for QA'ing so hard

⭐️ Brooks and Brian for leading so many releases recently


### Next Steps

**QA Team**: revamp the install-script testing process

**Caroline**: Create backport documentation on Confluence by next Design Discussion

**Team**: Check for disconjunction between RKE2 and K3s docs and fix


#### Upcoming Releases (k3s)

|                 | Code Freeze | Release Date | Release Captain | QA Automation Captain | QA Release Captain |
|:---------------:|:-----------:|:------------:|:---------------:|:---------------------:|:------------------:|
| v1.24.16+k3s1   | 7/14/23     |  7/26/23     |   Pedro and Johnatas     |  Bryan             |  Fran        |
| v1.25.12+k3s1   | 7/14/23     |  7/26/23     |   Pedro and Johnatas     |  Bryan             |  Fran        |
| v1.26.7+k3s1    | 7/14/23     |  7/26/23     |   Pedro and Johnatas     |  Bryan             |  Fran        |
| v1.27.4+k3s1    | 7/14/23     |  7/26/23     |   Pedro and Johnatas     |  Bryan             |  Fran        |



#### Upcoming Releases (rke2)

|                 | Code Freeze | Release Date | Release Captain | QA Automation Captain | QA Release Captain |
|:---------------:|:-----------:|:------------:|:---------------:|:---------------------:|:------------------:|
| v1.24.16+rke2r1 | 7/14/23     |  7/27/23     |     Brian       |  Bryan                |   Fran             |
| v1.25.12+rke2r1 | 7/14/23     |  7/27/23     |     Brian       |  Bryan                |   Fran             |
| v1.26.7+rke2r1  | 7/14/23     |  7/27/23     |     Brian       |  Bryan                |   Fran             |
| v1.27.4+rke2r1  | 7/14/23     |  7/27/23     |     Brian       |  Bryan                |   Fran             |



#### Goals this sprint

### Tooling (*Brian*)

* Backport tool: add cherry pick functionality
* OpDom work: Make ready for alpha release and use for releases next month
* Extend CLI tooling and add additional automation

### Customer Requests/Escalations (*Brad*)
* 

### Testing and Docs (*Derek and Ian*)
* More flags covered on integration tests

### Networking (*Roberto, Manuel and Thomas*)
* RKE2 `windows-bgp` support
* CNI update for RKE2
* Tailscale support (K3s)

### QA (*Shylaja*)
* Start using the new test framework and identify usability and improvements around it.
* Add references to docs while validating issues to help users as well as fill any gaps.


## Issues bumped from previous releases