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

# July 18th, 2024
## Agenda
- 10m News & Activity
- Discussion Topic: Contractual / Requirements-Based SLIM Infusion
  - @Hook and @Galen mentioned how SLIM's "best practices" may not be infused as much if projects are not required to. Discuss the options, pros, costs of requirements based infusion. 
- 10m [Container Security](https://github.com/NASA-AMMOS/slim/pull/156)
  - @riverma OPERA SDS, PDS-EN currently trialing this PR - others?
  - Possible talk on this upcoming
- 10m [DevOps Best Practice Guide](https://github.com/NASA-AMMOS/slim/issues/157) @riverma
  - With the departure of @ddalton, @riverma to pick up tab temporarily and seek contributions from sagar j. and community. 
  - Projects that are doing DevOps / continuous automation well - interested in collaborating on this?
