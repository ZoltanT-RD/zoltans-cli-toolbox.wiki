# GitHub releases

You can create a release to package software, along with release notes and links to binary files, for other people to use.

* Releases are based on [Git tags](https://git-scm.com/book/en/Git-Basics-Tagging), which mark a specific point in your repository's history.
* You can manually create release notes while managing a release. Alternatively, you can automatically generate release notes from a default template, or customize your own release notes template. For more information, see "[Automatically generated release notes](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes)."
* If a release fixes a security vulnerability, you should publish a security advisory in your repository. GitHub reviews each published security advisory and may use it to send Dependabot alerts to affected repositories. For more information, see "[About repository security advisories](https://docs.github.com/en/code-security/security-advisories/working-with-repository-security-advisories/about-repository-security-advisories)."
* Releases can be created [manually](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository), but that's not what I'm after...
* GitHub can be configured to automatically create releaseNotes! [see here](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes)

# GitHub Packages
GitHub Packages is a platform for hosting and managing packages, including containers and other dependencies. GitHub Packages combines your source code and packages in one place to provide integrated permissions management and billing, so you can centralize your software development on GitHub.

GitHub Packages offers different package registries for commonly used package managers, such as **npm**, RubyGems, Apache Maven, Gradle, Docker, and NuGet. 

You can configure npm to publish packages to GitHub Packages and to use packages stored on GitHub Packages as dependencies in an npm project. [see](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-npm-registry)

You can configure a workflow in GitHub Actions to automatically publish or install a package from GitHub Packages.  [see](https://docs.github.com/en/packages/managing-github-packages-using-github-actions-workflows/publishing-and-installing-a-package-with-github-actions)

[also](https://docs.github.com/en/actions/publishing-packages/publishing-nodejs-packages)


### resources
* https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases
* https://docs.github.com/en/packages/learn-github-packages