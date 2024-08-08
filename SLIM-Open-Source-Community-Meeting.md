# Meeting Information

## Description

This is our regular meeting with the SLIM Open Source Community. We discuss brainstorming topics, get feedback, discuss infusion and talk about latest work in-progress tickers & PR’s with contributors. 

The target community is:
- SLIM developers
- SLIM advisors / steering committee 
- SLIM users

If you’d like to add topics (or sub-topics to existing , please feel free to edit the wiki yourself by following the format in the notes already. For all topics, think about questions and discussion items you’d like to have the community talk about rather than simply providing an update (which you can do using SLIM’s GitHub tickets or PRs).

## Join Information

Occurs bi-weekly: Thursdays 11:05am - 12:00pm PST.

Microsoft Teams meeting
* Join on your computer, mobile app or room device [Click here to join the meeting](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MzZhMTc4YjktYWM2My00MzM3LThlYzgtMTU3ZWNhZWFlMjA5%40thread.v2/0?context=%7b%22Tid%22%3a%22545921e0-10ef-4398-8713-9832ac563dad%22%2c%22Oid%22%3a%2259f91b7c-ccef-4b92-80ff-1227c1f8094a%22%7d)
  * Meeting ID: 253 543 716 670
  * Passcode: tngr2Z
  * [Download Teams](https://www.microsoft.com/en-us/microsoft-teams/download-app) | [Join on the web](https://www.microsoft.com/microsoft-teams/join-a-meeting)
* Or call in (audio only)
[+1 323-813-7400,,222341155#](tel:+13238137400,,222341155#)   United States, Los Angeles
  * Phone Conference ID: 222 341 155#
  * [Find a local number](https://dialin.teams.microsoft.com/050d5f53-1121-4c8a-8fed-036dd963e1d4?id=222341155) 
  * [Reset PIN](https://dialin.teams.microsoft.com/usp/pstnconferencing)
* [Learn More](https://aka.ms/JoinTeamsMeeting)
  * [Meeting options](https://teams.microsoft.com/meetingOptions/?organizerId=59f91b7c-ccef-4b92-80ff-1227c1f8094a&tenantId=545921e0-10ef-4398-8713-9832ac563dad&threadId=19_meeting_MzZhMTc4YjktYWM2My00MzM3LThlYzgtMTU3ZWNhZWFlMjA5@thread.v2&messageId=0&language=en-US)


# July 11th, 2024
## Agenda
- 10m News & Activity
  - 🔔 New meeting series merging previously separated steering committee and developer meetings. Poll for new time among currently community members to be sent out.
  - 🔔 New [Continuous Testing](https://nasa-ammos.github.io/slim/docs/guides/software-lifecycle/continuous-testing/) guide on SLIM! (thank you @yunks128). See new v1.5 [Release Notes](https://github.com/NASA-AMMOS/slim/releases/tag/v1.5.0) (volunteers to help disseminate?)
    - Discussion:
      - @Stirling: shall we automate this? 
      - @Stirling: Slack workspace for SLIM
      - @Hook: having a mailing list allows for non-JPLers to receive updates (+1'd)
      - @Sean: Discord, RSS, WebHooks, etc. are other options
      - @Hook: moving comms to an open source setting early is a better idea to reduce friction
    - Action Items:  
      - Volunteers for future sharing of SLIM releases
        - unity-sds (Galen)
        - group (Galen, Adrian)
        - mighty-devs (Paul)
        - hysds-community (Hook)
  - 🔔 New SLIM community members: PDS-EN (POC's: Sean K., Jordan P.)
  - 🔌 Infusion updates we're aware of
    - Unity SDS (SPS) trialing [Continuous Testing Guide](https://nasa-ammos.github.io/slim/docs/guides/software-lifecycle/continuous-testing/) in this [PR](https://github.com/unity-sds/unity-sps/pull/94)
      - Action Items:
        - @riverma to coordinate with @Galen on this PR
        - @riverma to include a topic for next week for infusion via contractual / requirements
    - OPERA SDS successfully trialed [Secrets Detection](https://nasa-ammos.github.io/slim/docs/guides/software-lifecycle/security/secrets-detection/) guide. Working on infusing automation recommendations.  
    - HySDS currently trialing [Contributing Guide](https://nasa-ammos.github.io/slim/docs/guides/governance/contributions/contributing-guide/) in [this ticket](https://hysds-core.atlassian.net/browse/HC-528)
  - 🅿️ Recently updated [pull requests](https://github.com/NASA-AMMOS/slim/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-desc)
    - Discussion
      - @Hook: can we use LLM's to generate draft release notes that summarize the developer updates?
      - @Paul: co-pilot maybe does this
  - ℹ️ Recently updated [issues](https://github.com/NASA-AMMOS/slim/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc)
- 20m [SLIM-CLI](https://github.com/nasa-ammos/slim-cli) @riverma @yunks128
  - @riverma overview of [ticket](https://github.com/NASA-AMMOS/slim/issues/154) and [latest plan](https://github.com/NASA-AMMOS/slim/issues/154#issuecomment-2200831496)
  - @yunks128 first draft of the [use_ai](https://github.com/NASA-AMMOS/slim-cli/commit/6b9164d4a6eefcd63fe8b4ec9e2e050df1f3f7f6) function 
  - Interested beta testers?
  - Discussion:
    - @Galen @Adrian: perhaps we should rebrand the "--use-ai" to language that indicates it "just works"

# July 23rd, 2024
## Agenda
- 10m News & Activity
  - 🔔 SpaceOps paper
  - 🔔 NASA GenAI Workshop
  - 🔔 @riverma fall plans
  - 🔔 Possible new community members 
     - (@jamesray): [Launchbox](https://github.com/nasa-jpl/launchbox) + others
     - SPHEREx science data system
  - 🔌 Infusion updates we're aware of
     - OPERA SDS container scanning 
     - PDS EN and container scanning 
     - Possible inroads to 'Common Software & Solutions' team
     - Possible inroads to flight electronics testing
     - Possible contributions from CMU
- 20m Topic: Contractual / Requirements-Based SLIM Infusion
  - Demo (@riverma): latest leaderboard reports. https://github.com/nasa-ammos/slim-leaderboard
  - @Hook and @Galen mentioned how SLIM's "best practices" may not be infused as much if projects are not required to. Discuss the options, pros, costs of requirements based infusion.
  - Discussion notes:
     - It may be an up-hill battle
     - Possibly software management plans (not explicitly calling out SLIM but calling out artifact needs)
     - Idea for carrots: awards for passing SLIM checks well?
     - Link to existing standards or req's within leaderboard 
     - Example L4 or L5 reqs
- 15m Topic: SLIM-CLI
  - @riverma: Hackathon outcome and next steps 
  - @yunks128: AI features and progress
- 5m [Container Security](https://github.com/NASA-AMMOS/slim/pull/156)
  - @riverma OPERA SDS, PDS-EN currently trialing this PR - others?
  - Possible talk on this upcoming
- 5m [DevOps Best Practice Guide](https://github.com/NASA-AMMOS/slim/issues/157) @riverma
  - With the departure of @ddalton, @riverma to pick up tab temporarily and seek contributions from sagar j. and community. 
  - Projects that are doing DevOps / continuous automation well - interested in collaborating on this?
