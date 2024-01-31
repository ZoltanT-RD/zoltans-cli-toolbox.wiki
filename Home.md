**Driver & Owner**

[Zoltan Tompa](https://resdiary.atlassian.net/wiki/people/5aeb22e7b89e732c4c9222dd?ref=confluence)

**Objective**

a project housing all my custom tooling projects

**Due date**

_see milestones dates_

**Key outcomes**

\- easier maintainability of tools  
\- a place to house in-house tooling projects  
\- automatic builds and releases

**Status**

![](/wiki/plugins/servlet/status-macro/placeholder?title=not+started)

## ![(blue star)](/wiki/s/-1381755481/6452/69cb27863afae0a43065f4770914bec5f0c32fd6/_/images/icons/emoticons/star_blue.png "(blue star)") Problem Statement

Describe the problem and its impact. Include the hypothesis that's driving your work ("We think X will do Y, and we'll know we've succeeded if Z").  
Currently all my tooling are housed in projects they mostly belong to, however this way maintaining them causes a big overhead, so often are neglected.

By brining the tools to a well-built and automated CD/CI mono-repo, I’m hoping working on and utilising these scripts becomes easier.

I’m also hoping to use this to learn about mono-repo structures, CD/CI (tests, builds, auto -changelogs, -release and -package building), and npm, including publishing packages.

## ![(blue star)](/wiki/s/-1381755481/6452/69cb27863afae0a43065f4770914bec5f0c32fd6/_/images/icons/emoticons/star_blue.png "(blue star)") Scope

**Must have:**

*   pull all tools to a single repo
    
*   learn / gain confidence on GitHub
    
    *   actions
        
    *   issue tracking
        
    *   releases
        
    *   change-log
        

**Nice to have:**

*   learn and configure dependaBot
    
*   upgrade some of the tools
    

**Not in scope:**

*   add testing to the tools
    

## ![(blue star)](/wiki/s/-1381755481/6452/69cb27863afae0a43065f4770914bec5f0c32fd6/_/images/icons/emoticons/star_blue.png "(blue star)") Timeline, Milestones and deadlines

See the issue-tracking page [HERE](https://github.com/ZoltanT-RD/zoltans-cli-toolbox/issues)

## ![(blue star)](/wiki/s/-1381755481/6452/69cb27863afae0a43065f4770914bec5f0c32fd6/_/images/icons/emoticons/star_blue.png "(blue star)") Tools and Technologies

### source-control: **GitHub**

since all of the code-base is hosted on GitHub, it makes sense to utilise it for this project as well, so that knowledge acquired during this project will be useful for others as well.

### project management: **GitHub**

since I’ll be working on the project alone, there’s no need for overly complex management tools, so I’m inclined to use GitHub’s built-in issue-tracking and tagging system. it has the option to add milestones as well, and it should be enough for this project.

if it turns out it is not, I can always just switch to another system.

### CI/CD: **GitHub**

even though most, if not all of RD’s CI/CD is handled on Azure Pipelines, with the aim to learn something new, and to avoid adding more complexity than needed, I’ve opted to handle integration and delivery with GitHub Actions in this project.

### change-log & releases

[https://pnpm.io/pnpm-workspace\_yaml](https://pnpm.io/pnpm-workspace_yaml)

[https://colebemis.com/release-workflow-with-changesets/](https://colebemis.com/release-workflow-with-changesets/)

[https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob\_idruns-on](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idruns-on)

[https://github.com/DavidWells/pnpm-workspaces-example/releases](https://github.com/DavidWells/pnpm-workspaces-example/releases)

### mono-repo: **¿tbc?**

to be decided on, see; [https://github.com/ZoltanT-RD/zoltans-cli-toolbox/issues/8](https://github.com/ZoltanT-RD/zoltans-cli-toolbox/issues/8)

### package distribution: **npm**

since most package-managers (pnpm,yarn,bun) also uses npm’s package repository, it makes complete sense to utilise this for the built packages. engineers working on RD projects are also most familiar with npm, making this an obvious choice.

## ![(blue star)](/wiki/s/-1381755481/6452/69cb27863afae0a43065f4770914bec5f0c32fd6/_/images/icons/emoticons/star_blue.png "(blue star)") Reference materials

Add links to relevant research and any other key documents