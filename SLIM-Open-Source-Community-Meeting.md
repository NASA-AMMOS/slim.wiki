# March 13, 2025
## Agenda  

   - **AI-assisted documentation and website generation**
     - Updates and feedback from 
       - Rapid
       - Rapid2
       - RiverView (the project. coming soon from Cedric’s new project. Opportunity for SLIM)
     - This will be demoed to broader AMMOS program

# March 6, 2025
## Agenda  
  - **SLIM funding**
    - funding for SLIM ends this FY25
    - but asking for extension to FY26
      - one-pager writeup
      - ask for projects to get a few sentences quotes of how SLIM is useful
    - SpaceOps paper in the works
      - deadline will likely be extended to April 4, 2025
      - note that travel will be restricted
      - more NASA restrictions will be in place for travel considerations

  - **Return of Rishi**
    - Expecting SLIM project to return back to normal FTE levels of activities

  - **For SLIM Open Source Community Meeting, should we try rotating meeting hosts?**
    - Idea of these community meetings was discussions with projects
    - Volunteers for running meeting agenda?
      - Allows volunteers to get provide insights too from running meeting.
    - Can include others into this meeting as well.
    - Can also get meeting invites out to broader audience.
      - e.g. John Mastron (ITSD) for getting involved with cyber aspects.
    - can also try turning on Teams transcriptions

  - **New Process Improvement: Continuous Deployment #68**  
    - Draft in progress: https://github.com/NASA-AMMOS/slim/blob/continuous-deployment/docs/guides/software-lifecycle/continuous-deployment/readme.md
    - Continuous Deployment Starterkit ("Hello World") draft in progress:
https://github.com/NASA-AMMOS/slim-cd-starterkit
    - What is best strategy for these starter-kits? e.g. generalized starter-kits to capture many use cases? or focused use case kits?
      - Keep it simple
        - Focus on one example of continuous delivery and continuous deployment example.
        - Smallest step possible.
      - What is deployable--by us?
      - For deployment, what can be handed off to users to use?
      - Less guides and more automation usable artifacts.
    - How to capture nuances of deployment such as deployment for I&T, blue/green rollout, in-place version updates, etc?
    - Can the guides be helpful if do not reference specific technologies?
    - We can start with the high-level best practices and strategy guides, then complement with simple technology-specific starter kits.
    - Strategy can include linking to many existing starter kits. We do not need to do it all. And collect contributions.
      - Example hello world CI/CD tutorial: https://www.atlassian.com/devops/continuous-delivery-tutorials/continuous-deployment-tutorial
      - Example starter kit: https://github.com/kriasoft/react-starter-kit "The web's most popular Jamstack front-end template (boilerplate) for building web applications with React"
    - The AI-assisted approaches were very helpful to run locally on laptop/desktop.

  - **How can users infuse SLIM on their own?**
    - Hook: Science algorithm developer users are not as experienced in usage of these tools as platform developers. There is a great gap and therefore great potential impact from SLIM automation and best practices guides.
    - use of local LLM to assist users of infused use.

  - **SLIM leaderboard results and guidance from there -- SLIM Chatbot ?**
    - Can help guide users for areas where they scored <100% on leaderboard
    - Can leverage on-premise “local” GPUs on Gattacca2
      - Connected via port-forward into Gattacca2’s GPU running local llama 
    - https://wiki.jpl.nasa.gov/display/hpc/Local+Gen+AI+Web+Interface+Setup+on+HPC
      - Approach requires end-users of SLIM to also have Gattacca2 HPC account.
      - Currently, only the web UI interface is exposed via the port forward.
      - SLIM CLI use of LLM via port is not yet supported.
        - Prototype could also access AMMOS' AWS Bedrock service in use.
      - cyber implications with use of local/remote port forwarding
    - Could MGSS host something like this to help lower barriers.
    - AWS BedRock is also cheap...  ~$30/month
    - A local hosted model can also be more compliant with security, PII, FISMA, etc. policies
    - Future scenario of being able to add "SLIM tool" in OpenAI web UI.
    - AMMOS funding for this would have to be framed as "prototype".
    - We have already heard science users asking if they can continue to use this after the initial bootstrapping of documentation and website, but continually with their algorithm code updates.
    - We are coming up with shared approaches ("standards") for this.
    - We are determining automation for this.
      - e.g. can we leverage existing uses of GitHub Actions?


# February 20, 2025
## Agenda  

  - **New Process Improvement: Continuous Deployment #68**  
    - updates and feedback on initial draft guide on continuous deployment at https://github.com/NASA-AMMOS/slim/issues/68#issuecomment-2608552308
    - target not just guides, but templates
    - can target specifics for different technologies
       - ElasticSearch/OpenSearch
         - index management that facilities cluster deployment.
       - AWS SSM
         - information store approaches
         - naming schemes
       - K8s
         - Containers for deployment of micro-services
     - starter-kit for deployment a hello world project that does CI, CD, 
       - Maven may had similar concepts: https://maven.apache.org/guides/introduction/introduction-to-archetypes.html
       - Archetype is a Maven project templating toolkit

  - **community feedback on updates post AI-assisted document generation**
    - Best practices for maintenance of web presence --after they have used SLIM CLI for AI-assisted document generation
      - For documentation, some projects do not have PR overhead for review for updates. Code is different. PRs are not the solution to everything.
      - We want to encourage people to write documentation. This tool and template will help with this.
      - Would other compliance be also applicable? e.g. 508?
        - Unity pushes documentation straight to gitbooks.
      - The risk of updating public website is higher than internal wiki. So need to provide guidance on these processes and procedures.
      - SLIM should help empower projects, not tell them how to do their jobs.
    - Messaging that these AI-assisted documentation is not intended to be full-on replacement for website.
    - started kit should include other automation needed for this.
      - yml to github action
    - Infusion starting points to mature before expanding to other projects
      - RiverView and RAPID
      - HySDS
    - 


# February 6, 2025
## Agenda  

  - **New Process Improvement: Continuous Deployment #68**  
    - updates and feedback on initial draft guide on continuous deployment at https://github.com/NASA-AMMOS/slim/issues/68#issuecomment-2608552308
    - NISAR
      - blue/green deployment--focusing on ES/OpenSearch blue/green deployments. 
    - SWOT
      - initial blue/green deployments in use
    - Joint approach being looked into.
      - How to reduce deployments down to ~5-minutes
      - Generate strategy of decouping more of ball of state from key microservices. This will allow for smoother blue/green deployment.
    - any others that are different from these SDSes?
    - There is a large delta from generalized deployment to blue/green deployment
      - Suggestion for clarifying the purpose and need of each recommendation.
      - categories for different project types
    - Avoid human-in-the-loop approaches
    - SRL
      - downtime deployment with Kubernetes + ArgoCD -
https://jpltube.jpl.nasa.gov/watch?v=POtCNS
      - K8s facilitated deployment
      - software that managements deployment--even in runtime.
    - How can we advanced projects to more zero-downtime during updates
    - Kubernetes may not support all kinds of software.
      - Dependency on Helm, so limited to K8s-based deployments.
    - Terraform can help managed the AWS glue layer
    - Even guidance of selection of technologies for automation would be useful.
    - Can also decompose the guide into different platforms, tooling, design of data/services, etc.
    - Unity
      - similar goals of updating the services but not the "data-base". need best practices for this.
    - Testing
      - Need to consider testing aspects to how the blue/green deployments are done. to enable testing different versions in various venues.
    - Making automaton of deployment and testing should be considered more up front.
      - automate deployment early, and also automate the testing of "multi environment", to prove environment-agnostic IaC
    - Best practices for handling environment variables to allow for easier transitioning of deployments.
      - Unity using AWS SSM for this
    - A life-cycle approach?
      - what recommendations would be needed and at what phase of project? what is needed up-front, vs during dev, vs at I&T, vs when in ops.
    - Lessons Learned on SSM
      - DataDrive had scaling issues with AWS SSM from lamda
        - caching on lambda could also help.
      - Old SRL deployment process diagram that may be helpful
    - Decouple technologies from general guidance.



  - **ES2A Making Satellite Surface Water Hydrology Actionable for Science and Society**
    - kick off meeting
    - interest in using SLIM to bootstrap online website and documentation via LLM
      - Routing Application for Parallel computatIon of Discharge (RAPID) : the modeling software
        - Current RAPID website: http://rapid-hub.org/
        - RAPID repository https://github.com/c-h-david/rapid
      - WaterView - the ES2A project
        - "Making Satellite Surface Water Hydrology Actionable for Science and Society"
        - this does not yet have any online github presence and can benefit from AI-assisted bootstraping

  - **Local LLaMA Integration**
    - Installing via pip install slim-cli

  - **New improvements for AI-assisted docusaurus website / documentation for open source projects**
    - Follow-up on improvements for AI-generated Docusaurus documentation
    - HySDS Update https://hysds.github.io/
    - WaterView/RiverView https://yunks128.github.io/NASA-WaterView/
    - suggestion to have different persona targets
      - similar to the existing sections on "for developer" and "for operators",
      - "for science algorithm developer"
    - planning to use templatize LLM prompt to generate each section.
    - current use case is to use SLIM upfront to provide the bootstrap upfront--as this is the main pain points currently.
    - Review processing
      - Generated content would go into branch.
    - Versioning
      - Ensure of handling software versions and documentation to versions.


# January 23, 2025
## Agenda  

  - **ES2A Making Satellite Surface Water Hydrology Actionable for Science and Society**
    - Cedric finally received funding (initially Caltech risk funding) and planning to start next week.
    - will include 0.1 FTE for SLIM!
    - project is being reshaped into a multi-center proposal with Cedric David (JPL), Sujay Kumar (GSFC) and Chris Haines (MSFC).
    - expectations.md and code of conduct, governance ([work in progress](https://github.com/yunks128/slim/blob/main/docs/guides/governance/contributions/code-of-conduct/EXPECTATIONS.md)) [issue #173](https://github.com/NASA-AMMOS/slim/issues/173)
      - started a [document of expectation/code of conduct](https://github.com/yunks128/slim/blob/main/docs/guides/governance/contributions/code-of-conduct/EXPECTATIONS.md) for open science to reflect our current discussion in this issue: https://github.com/NASA-AMMOS/slim/issues/173
      - Cedric: _"The concept I had in mind for EXPECTATIONS.md is more along the lines of outlining how to sustainably work together with the software authors, in the special case for which the authors are scientific researchers whose research is competitively funded."_
        - long the lines of, _"If you find our software helpful, consider collaborating with us so we can advance science together."_
      - "European Code of Conduct for Research Integrity": _"All partners formally agree at the start of their collaboration on expectations and standards concerning research integrity, on the laws and regulations that will apply, on protection of the intellectual property of collaborators, and on procedures for handling conflicts and possible cases of misconduct."_
      - recent federal policies included DEI guidance on code of conduct.
        - Is there guidance from NASA on this?
      - The original gap was more on Collaborative Expectations,  and less on existing code of conduct integrity.
        - More focused on perspective of science user community.
        - for Collaborative Expectations, can we add context on clarifying research expectation.
      - Is this out of scope for SLIM?
        - We are here for technical guidance.
        - These are also part of SLIM guides, templates, etc.
        - Science community here has this issue on expected collaboration and code of conduct.
      - Can assess how much of this is covered with TOPS Code Of Conduct, get some momentum in tat direction.
    - slim-leaderboard : can scan which best practices are missing in Routing Application for Parallel computatIon of Discharge (RAPID) : https://github.com/c-h-david/
      - not yet included in slim-leaderboard but can include.


  - **Release - Process Improvement: Continuous Delivery (#69)**  
    - GitHub link: [[Continuous Delivery Issue #69](https://github.com/NASA-AMMOS/slim/issues/69#issuecomment-2386755106)]
    - see https://nasa-ammos.github.io/slim/docs/guides/software-lifecycle/continuous-delivery/
    - includes GitHub Actions Workflow Example for PyPI Project Continuous Delivery
      - https://nasa-ammos.github.io/slim/docs/guides/software-lifecycle/continuous-delivery/#5-github-actions-workflow-example-for-pypi-project-continuous-delivery
    - new working template for Docker Hub Continuous Delivery
      - https://github.com/NASA-AMMOS/slim/issues/69#issuecomment-2608849194
    - w.r.t. anaconda licensing issues, what about delivery to conda-forge ?
      - independent of potential JPL-wide site license for Anaconda, projects may benefit from continuous delivery to conda-forge, miniforge, etc.
    - existing missions like NISAR/SWOT also use packages and intenral Artifactory. Similarly, Unity/MDPS uses DockerHub, Dockstore, ECR, and so may provide some feedback #69.


  - **New Process Improvement: Continuous Deployment #68**  
    - GitHub link: [[Continuous Deployment Issue #68](https://github.com/NASA-AMMOS/slim/issues/68#issuecomment-2608552308)]
    - focus for SLIM could be in generalizing the best practices from these technology-specific approaches.
    - examples of how to apply tool-specific examples.
    - importance of getting more than one example in practice.
      - NISAR is working specifically on lowering downtime in blue/green deployment--focusing on ES/OpenSearch CCR (cross-cluster replication)
      - SWOT
      - any others that are different from these SDSes?


  - **Open Source Web Presence: LLM-Based Content Generation**  
    - Context:  
      - A significant number of science algorithm users may benefit more from this feature compared to project developers.  
      - The LLM-based content generation feature of SLIM might add greater value than the best practices repository generation. 
      - There is an evident demand among science team algorithm developers, especially more than CS-oriented developers.  
    - Objectives:  
      - Prototype **SLIM CLI LLM Docusaurus** generation process  
    - Explore potential use cases:  
      - **HySDS**  
        - Prototype website: [[HySDS GitHub](https://github.com/yunks128/hysds.github.io)]  
    - updated SLIM CLI documentation with new feature
      - https://github.com/NASA-AMMOS/slim-cli?tab=readme-ov-file#generate-docusaurus-documentation
      - AI-Enhanced Documentation: enables AI enhancement of the documentation using supported language models, including local llama 3.3
        - Overview: Project description, features, and key concepts (from README)
        - Installation: Setup instructions and prerequisites
        - API Reference: Auto-generated API documentation from source code
        - Guides: User guides and tutorials
        - Contributing: Contributing guidelines
        - Changelog: Version history and recent changes
        - Deployment: Deployment instructions and configurations
        - Architecture: System architecture and design documentation
        - Testing: Testing documentation and examples
        - Security: Security considerations and guidelines
    - potential template for Dinosaurus website with key documentation sections (each section would be generated by a templated LLM prompt)
        - Overview: Project description, features, and key concepts (from README)
        - **Key concepts**
        - Architecture: System architecture and design documentation
        - Installation: Setup instructions and prerequisites
        - API Reference: Auto-generated API documentation from source code
        - Guides: User guides and tutorials. **For Developers. For Users/Operators**
        - Contributing: Contributing guidelines
        - Changelog: Version history and recent changes
        - Deployment: Deployment instructions and configurations
        - Testing: Testing documentation and examples
        - Security: Security considerations and guidelines
        - **FAQ**
        - **Community**
      - this can be part of an agentic workflow in the newer LLM models. it can handle these steps.
    - provide documentation on downloading local models (big models like llama3.1 405b parameters) 
    - short video for introduction, or mightydev presentation (install llama, slim-cli, etc., targeting local models) -> write a issue ticket 
    - hard to run a model for scientists -> we should make it easier, more accessible. 

  - **Suggestions from the Community**


# December 12, 2024  
## Agenda  

- News & Activity  

  - **New Process Improvement: Continuous Delivery (#69)**  
    - GitHub link: [[Continuous Delivery Issue #69](https://github.com/NASA-AMMOS/slim/issues/69#issuecomment-2386755106)]
    - Goals:  
      - Iterate on feedback with the SLIM community  
    - Next steps:
      - provide real world examples (slim-cli, slim-leaderboard -> pypi project) 
      - provide Github Actions Workflow template 

  - **Open Source Web Presence: LLM-Based Content Generation**  

    - Context:  
      - A significant number of science algorithm users may benefit more from this feature compared to project developers.  
      - The LLM-based content generation feature of SLIM might add greater value than the best practices repository generation. 
      - There is an evident demand among science team algorithm developers, especially more than CS-oriented developers.  

    - Objectives:  
      - Prototype **SLIM CLI LLM Docusaurus** generation process  
    - Explore potential use cases:  
      - **HySDS**  
        - Prototype website: [[HySDS GitHub](https://github.com/yunks128/hysds.github.io)]  
      - **MAAP**  
        - Prototype website: [[MAAP GitHub](https://github.com/yunks128/icesat2_boreal-docusaurus)]
        - 
      - **VICAR**  
        - Explore Markdown conversion from PDF user guides.  
        - Prototype: [[VICAR Quick Start Guide](https://github.com/yunks128/VICAR/blob/master/vos/docsource/vicar/VICAR_Quick_Start_Guide_5.0.md)] 


- Suggestions from the Community 
  - Time zone for the meeting invite 
  - Ready for external folks to join! 
  - Jeff Leach: AWS event recap
    - NASA ongoing effort: Claude 3.5 for code generation for AWS Bedrock 
    - More interested in open source code generation

- Next steps:  
  - provide documentation on downloading local models (big models like llama3.1 405b parameters) 
  - short video for introduction, or mightydev presentation (install llama, slim-cli, etc., targeting local models) -> write a issue ticket 
  - hard to run a model for scientists -> we should make it easier, more accessible. 



# October 30, 2024
## Agenda

- News & Activity

  - SLIM Leaderboard overall scoring & nightly scanning repos. 
    - includes statistics of compliance.
      - e.g. https://github.com/NASA-AMMOS/slim-leaderboard/blob/main/examples/slim-maap-config-leaderboard.md#summary-statistics
    - scoring needs to be updated. 
      - KS will add documentation of current scoring logic. 
      - Can we manually change the score? (e.g., a repo with all required sections would have 100%, but the content can be way off. Or a repo with a perfect readme with a different section names, not compliant with best practices, would have 50% score.) 
      - What's the original goal of slim-leaderboard? - Ensure the necessary files exist. conform to the guidelines. 

  - HySDS website generated by docusaurus + genAI: https://github.com/yunks128/hysds.github.io
    - Originally SLIM CLI used to bootstrap new open source projects. e.g. starting with infusing tempalted best practices and guides.
    - _Now prototpying usage of SLIM CLI and genAI to help generate content for open source websites and documentation._
    - Are there any other projects interested in joining SLIM approach of leverging genAI for content generation as well?
    - Generated quick start guide steps are misleading. Needs manual changes. 

  - Will be presenting brief intro to SLIM to the ESA (European Space Agency) MAAP teams next week.
    - First exposure of SLIM to international community.

- suggestions from community:

  - python-starter-kit (@John Engelke): https://github.com/NASA-AMMOS/slim/issues/167#issuecomment-2420285708
    - Introducing trusted publishing (pull request): https://github.com/NASA-AMMOS/slim-starterkit-python/pull/16/files#r1824835342 
    - slim-starter-kit/.github/workflows/python-publish.yml 
    - test trusted publishing on slim-cli (@KS) 

  - questions from John
    - slim-registry.json needs to be updated manually; John is making a folder called "Continuous Deployment". 
    - slim-registry.json -> how to update this? look at the contribution guide and find what to do? 
    - _category_.json: do we need this file? 
    
  - guide on security scanning (John): 
    - pull request (#148)
    - Jeff's comment: We need a license for SonarCloud. 
    - Next step: merge pull request and further changes later. 

# October 17, 2024
## Agenda

- News & Activity
  - Please note that the next meeting on October 31, 2024, will take place in room 168-532, instead of the usual 168-425, due to the Section 398 Halloween event.
  - results of ROSES F.7 OSTFL proposal awards
    - 14% success rate.
    - There was less funding to F.7 program areas and so they could not fund everything they had intended.
    - F-Prime got "selected". Was Rishi/SLIM part of this proposal?
    - HySDS got "selectable"
    - MMGIS got "selectable"
    - SDAP: not selected
    - AERIE: got "selectable"
  - ES2A RAPIDS: year 1 includes 0.15 FTE for SLIM involvement.

- suggestions from community:

  - MAAP infusion efforts
    - Share new infusion and get suggestions from community
    - Infusion will be with new community of science users, and not just platform developers.
    - Many of the users are at UMD and international (e.g. ESA, CEOS)
    - We can clarify how SLIM is difference from TOPS.
      - How SLIM contributes to TOPS objectives.
      - e.g. How it contributes to permissive license?
    - As we engage with more community, would/should this SLIM community meeting be public? Would this slow down these bi-weekly meetings? It needs to scale out in a different way as we branch out.
      - Meeting notes and Slack (linked to AMMOS) are already public.
      - This will be more relevant as we engage with external-to-JPL projects.

  - NASA Software Slack org that is open
    - Would NASA AMMOS be willing to host this?
    - AMMOS Slack is currently free-tier (therefore limits to 10K messages rolling)
    - What about public github discussions that is open?
    - Slack is targeting a different velocity of discussion.


  - feedback on RAPIDS-related expectations.md and code of conduct, governance ([work in progress](https://github.com/yunks128/slim/blob/main/docs/guides/governance/contributions/code-of-conduct/EXPECTATIONS.md))[ issue #173](https://github.com/NASA-AMMOS/slim/issues/173)
    - How a project conducts open research?
    - existing code of conduct was mainly focusing on behavioral aspects.
    - How projects can communicate how researchers reuse code, attribution, and expectations of collaboration.
    - Cedric pitched this to Crawford. Should this be in a code of conduct, or expectations md?
    - Can we find other researchers who are conducting this with TOPS?
      - Should we post these questions on TOPS?


  - [New Process Improvement Need]: Continuous Delivery
[#69](https://github.com/NASA-AMMOS/slim/issues/69#issuecomment-2386755106)
     - potential next steps?
       - Finalize Repository and Naming Conventions
         - Several repository and naming conventions are outlined (e.g., PyPI, DockerHub, Maven).
         - Confirm and document the agreed-upon repository choices, especially for large datasets (Zenodo, Science Data Bank, etc.). Need to decide whether AWS CodeArtifact should be integrated or rejected (compared to PyPi?).
       - Automation for CI/CD Pipeline
         - The primary need is to automate the build and push processes to the chosen repositories. GitHub Actions/Workflows is the suggested tool.
         - Create and share reusable workflow templates for common repositories like PyPI, Maven, and DockerHub.
       - Handling Large Test Data
         - You may centralize smaller test datasets (<2GB) in cloud-based version control systems (VCS) like GitHub Releases, but larger datasets need a solution, possibly using S3 or DAAC for Earth data.
            - devs have tried splitting large files.
            - gitlfs backed by artifactory
            - Zenodo has repo limits of 50GB
            - TOPS has requirement for NASA to have a referencable software copy
         - Define a clear storage and retrieval strategy for both small and large test data, including cost considerations for S3.
         - Set up scripts or workflows to handle dataset uploading, retention, and versioning.
       - Guide Creation
         - A SLIM best practices guide is needed to compile all the aforementioned strategies, repository decisions, automation workflows, and versioning schemes.
         - Draft the continuous delivery guide, starting with the repository, automation, and versioning steps. This guide can be integrated into the repository's docs folder.
       - Continuous Testing Integration
         - Since the continuous delivery process also involves ensuring that packages are tested before release, integrating a continuous testing strategy will strengthen the CD process.
         - Build upon the recent Continuous Testing Guide ([New Best Practice Guide]: Continuous Testing Guide and Checklist #110) by linking the testing pipeline to the delivery pipeline, ensuring tests are automatically executed before artifacts are published.
     - Other projects have elements of this. Should we check with them? e.g. MIPL, NISAR, SWOT, OPERA, SMAP, etc.
     - This seems to be a large ticket. Should it be broken up into smaller items? different guides from CD, CI, CD
     - Prior approach is smaller concrete implementations and write guide for each.
     - How do we do full integration of the steps of CI, CD, CT, CD?
     - How to accommodate different approaches? Keep it at ghig level
     - Solicite inputs from Mighty Devs community?

# October 3rd, 2024
## Agenda

- 5m News & Activity
  - Continuous testing plan best practice is **infused** into JPL's ROSA (Robot Operating System Agent)
    - Much thanks to Rob Royce
    - https://github.com/nasa-jpl/rosa/pull/24
    - how was PR initiated?
      - this infusion used the SLIM-CLI-generated best practice
      - CLI scans and generated testing plan, then submitted PR.
      - opportunity for CLI usage by external repo (outside of AMMOS) for best practices of using CLI.
        - action item: @KS - SLIM-CLI readme could include some of these examples.
        - @RobRoyce could also try the contribution back to SLIM.
        - _this example highlights external community contribution._
   - @Sean usage of SLIM in PDS
     - image security also now being used in PDS
     - this has impacts of two-way contributions

- 30m suggestions from community:

    - [Guide on Code Security Scanning #148](https://github.com/NASA-AMMOS/slim/pull/148)
       - https://github.com/NASA-AMMOS/slim/pull/148#issuecomment-2240048198
          - Jeff asked: "It would be helpful to get an example of how to use sonarCloud and sonarQube in the action to align with updated guidance from NASA MGSS. Some of this work my already have been performed by Elyssa but it would be good to have it documented here as well."
       - Public repos of MGSS accidentally had sonarcloud scanning enabled. e.g. FEI.
       - How generalized should the best practices guide be?
         - "how prescriptive should the recommendations be?"
         - sonarQube is a technology solution used at JPL. Not all repos may be using this.
         - The landscape of MGSS scanning guidance has shifted to more open source scanners.
         - Should the guide cite JPL-specific tools in use?
         - CMU has recommendations (report) on code scanning, with eye towards NASA AMMOS and with SLIM.
           - an CMU SEI person can contribute via SLIM to the code security scanning guide.
         - We can offer some options to people, and modify it for their own project-specific use.
           - Generic decision tree approach recommendation over technology selection.
         - We will need to keep these guides decoupled: JPL-internal projects (on JPL GHE) and public projects (on github)
           - JPL GHE has enabled github-actions so this helps to normalized the recommendations across internal and public repos.
         - Can we create PRs to help bootstrap projects?
            - common compliance
            - testing frameworks
       - Sonar Cloud is managed services, Sonar Qube is what JPL uses.
       - Keep with nomenclature of inner source and outer source
         - current consolidated list allows users to make their own decision.
       - JPL also uses tool Scrub, easy UI, report generation. includes code-QL.
         - this is a NASA-wide tool. "inner" here is NASA-wide.
         - https://github.com/nasa/scrub/

    - [Python Starter Kit: Trusted publishing and documentation refresh #167](https://github.com/NASA-AMMOS/slim/issues/167) (John Engelke)
      - John at testing phase before ready for potential infusion projects can try.
      - should CAE be involve/inform of this?
      - action item: @Paul/@Hook to reach out to CAE, Alex Decharez?
      - CAE also has existing guides that overlaps with SLIM
      - isn't CAE already like the implementing body?
      - SLIM can help funnel users to CAE tools.

    - #slim-users public-facing slack channel (Paul Ramirez)
      - NASA AMMOS slack org
        - has user channel that is _linked_ to channel #nasa-ammos-aerie-users in JPL slack org
        - #mmgis-users
        - would SLIM like something similar
        - in conversations with NASA HQ if AMMOS slack org can take on public slack accounts...
      - how to we engage broader NASA community
      - upcoming use case: MAAP has its own slack org that we can also link with for engagement.
      - NASA slack org has more requirements for public users to join
      - _Paul suggests to specifically link AMMOS slack org and JPL slack org. Implies new users will need to join AMMOS to be linked to JPL Slack slim channels e.g. #slim-users_ Projects with existing Slack orgs can join AMMOS via Slack Connect.


# September 18th, 2024
## Agenda
- 10m News & Activity
  - @hookhua filling in leadership while @rishiverma out
  - Galen on developing a GenAI best practice
    - evaluation of different LLM models, best practices for code development, 
    - one gap we experience is best practices for a code repo for how to structure utilization of LLM such that we can switch out different models when newer models are released. e.g. OpenAI o1 vs 4o as a seamless change.
    - handling large diversity of models and constant flux
    - best practices use of LLM for code gen.
    - we should put this into a ticket. assign to @galen (todo)
    - @hookhua: opportunity for adding best practices on prompt engineering for thinking step-by-step, agentic step and reasoning, reflectoin, and safety alignment. But many newer models like OpenAI o1 does this built-in. So what are some recommendations by model types?
  - @John has task working on user support tool by plugging into hugging-face.
    - will add ticket on best practices for ai user chatbot. how to structure LLM-based chatbot code for user support documentation. (todo)
    - what are costs associated with this? citizen science non-profit open source project.
  - access to GPUs for development?
    - JPL HPC program has some H100 GPUs with 64GB memory supporting 70B parameter llama models
    - ITSD Azure OpenAI API CoPilot pilot project - free for now, there is a possibility that they may start charging in FY25
  - 🔌 Infusion updates we're aware of
     - SPHEREx: will be following up. internal code repos at Caltech.
     - Unity: updated [leaderboard](https://github.com/NASA-AMMOS/slim-leaderboard/blob/main/examples/slim-unity-leaderboard.md), pull request of testing plan for all repositories, slim-cli readme update on infusion to multiple repositories
       - many not yet updated with: GitHub: Vulnerability Alerts 	GitHub: Code Scanning Alerts 	GitHub: Secret Scanning Alerts 	Secrets Detection 	Governance Model 	Continuous Testing Plan
     - `slim-cli` infusion to any other projects?
       - @ks trying it with ROSA (robot operating service agent?) repos and infusing best practices.
          - what is the state? any feedback? will follow up. encourage to use github discussions to foster community (todo)
     - potential new infusions
        - MAAP
          - platform code repos
          - UWG code repos
            - some of the code is in gitlab and some in github.
              - open ticket for testing on gitlab (todo @ks)
          - collaboration opportunities with NISAR?
              - many of this community code is in gitlab
        - Routing Application for Parallel computatIon of Discharge (RAPID)
          - https://github.com/c-h-david/rapid/
          - SLIM best practices open science from the start, different from existing SLIM software developer-centric repos.
          - potential for best practices for:
            - open science community engagement
            - derivative work
            - attribution
            - citations of published works, code, model, and datasets.
         - Zenodo
           - PDS also uses Zenodo for publishing artifacts and DOI citations.
           - on ImgSPEC/SISTER, we worked ORNL DAAC and LP DAAC. DAACs handled Zenodo.
     - Any other updates?
     - what is SLIM's readiness for projects with existing gitlab repos?
       - should SLIM CLI be less focused on github? graphql on github may not be as portable to other repos like gitlab and bitbucket.
- 15m suggestions from community:
     - Cookiecutter (Lewis McGibbney)
        - https://github.com/cookiecutter/cookiecutter
        - A cross-platform command-line utility that creates projects from cookiecutters (project templates), e.g. Python package projects, C projects. 
     - slim-starterkit-python template for JPL GHE innersource projects? (Godwin Shen)
- 10m Product & Docs Website 
  - Discuss PR: https://github.com/NASA-AMMOS/slim/pull/169
  - Feedback / discussion notes:
    - RAPID has paint-point of how best to evaluate public PRs
- 10m Topic: FY25 Q1 plan - continuous delivery
- SLIM casual lunch time after the community meeting 

# September 5th, 2024
## Agenda
- 10m News & Activity
  - 🔔 Reminder: @riverma fall plans and @hookhua leadership
  - GitHub co-pilot license conversations ongoing
    - Galen is working on developing a GenAI best practice
  - 🔌 Infusion updates we're aware of
     - OPERA: product website (PR: https://github.com/NASA-AMMOS/slim/pull/169) infused
     - Mission control systems integration, test & development group discussions for SLIM infusion (Gus Razo's group) 
     - SPHEREx: Caltech project (Rishi will follow up and connect them with the SLIM team) 
     - Any other updates?
- 15m Topic: SLIM-CLI updates
  - Discuss infusion goals: IDS and Unity (KS will follow up and infuse slim-cli by end of September)
  - Feedback / discussion notes:
    - Paul suggested integrating complete information, including slim leaderboard and slim-cli.  
  - slim-cli improvement & bug fixes: Pypi package by @nutjob4life (`pip install slim-cli`), unit tests, forking/custom-remote support, prompt improvement by @riverma, best practice link fix, proper error message & exit when OpenAI/Azure key missing by @yunks128
  - current issues: https://github.com/NASA-AMMOS/slim-cli/issues
- 15m Next SLIM release:
  - See draft notes by clicking "Generate release notes" here: https://github.com/NASA-AMMOS/slim/releases/new
  - Feedback / discussion notes:
    - Automatically release with every PR
- 10m Product & Docs Website 
  - Discuss PR: https://github.com/NASA-AMMOS/slim/pull/169
  - Feedback / discussion notes:
- 10m Topic: FY25 Q1 plan - continuous delivery
- SLIM casual lunch time after the community meeting 

# August 21st, 2024
## Agenda
- 10m News & Activity
  - 🔔 Reminder: @riverma fall plans and @hookhua leadership
  - NASA GenAI Workshop (Monday, August 19th): SLIM presented at 10:55am - 11:25am 
  - ICSE toolkit discussions for SLIM infusion
  - GitHub co-pilot license conversations ongoing
    - Possible SLIM guide?
  - 🔌 Infusion updates we're aware of
     - NISAR ADT: container scanning and secrets scanning SLIM best practices
     - ROSA: README, and other repo essentials
     - Any other updates?
     - Possible inroads with MAAP (@hookhua)
- 20m Topic: SLIM-CLI demonstration (to be discussed at GenAI workshop)
  - Demo: @yunks128: slim-cli apply --use-ai
  - Feedback / discussion notes:
    - Hook: This could be used to upgrade best practices with new versions
    - Rishi: we should be smart about the context we send per best practice. For example, send GitHub API info instead of code repo information for Governance guide, etc.
- 15m Planning board discussion for FY25
  - See: https://github.com/orgs/NASA-AMMOS/projects/3/views/4
  - Contributors and alignment needed!
- 10m Changelog guidance
  - Discuss ticket: https://github.com/NASA-AMMOS/slim/issues/166
- 5m Open Pull Requests:
  - Overview and discussion https://github.com/NASA-AMMOS/slim/pulls


# August 8th, 2024
## Agenda
- 10m News & Activity
  - 🔔 SpaceOps paper: abstract submitted: Rishi, KS, Paul
  - 🔔 Reminder: NASA GenAI Workshop (Monday, August 19th): SLIM will present at 10:55am - 11:25am 
  - 🔔 Reminder: @riverma fall plans
  - 🔌 Infusion updates we're aware of
     - OPERA SDS: grype (container scanning guide) infused, secrets detection guide infused, contributing guide currently under infusion
     - Unity SDS: continuous testing (unity-sps), README guides (unity-cs) 
     - Any other updates?
        - IDS
        - PDS-EN
        - HySDS
        - F'Prime
     - Possible inroads with ICSE toolkit
     - ExoPlanet: possible inroads of infusion
     - SPHEREx: possible inroads of infusion
- 20m Topic: SLIM-CLI demonstration (to be discussed at GenAI workshop)
  - Feedback on tool?
  - Demo: @riverma: gap identification using slim leaderboard scans
  - Demo: @riverma: slim-cli list, apply, apply-deploy
  - Demo: @yunks128: slim-cli apply --use-ai
  - Feedback / discussion notes:
    - Adrian: tool seems git-centric. Is it architected in an extensible way?
    - Hook: should we team up with the institution to infuse best practices with many projects?
    - Sean: can we put this on PyPI?
    - John: GraphQL can be abstracted 
- 10m Changelog guidance
  - Discuss ticket: https://github.com/NASA-AMMOS/slim/issues/166
- 5m Open Pull Requests:
  - Reviewers needed! https://github.com/NASA-AMMOS/slim/pulls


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

