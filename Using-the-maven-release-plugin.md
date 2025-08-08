## Pre-requisites

1. The AEM archetype already includes the [Maven Release Plugin](https://maven.apache.org/maven-release/maven-release-plugin/)
2. SCM configuration in the parent pom.xml

This does not apply for AEMaaCS since AEMaaCS controls and orchestrates the releases via pipelines. 

## Release steps using the plugin 
1. Dry Run (highly recommended)
`mvn release:prepare -DdryRun=true`

* This command will simulate the release process:
* It will check for uncommitted changes.
* It will prompt you for the release version (e.g., 1.0.0), the SCM tag name (defaults to the release version), and the new development version (e.g., 1.0.1-SNAPSHOT).
* It will update the pom.xml files with the release version.
* It will create a temporary tag.
* It will revert all changes.
* Crucially, it will NOT commit or push anything. Check the console output for any errors.

2. Prepare the release:  `mvn release:prepare`

* Check for uncommitted changes: Fails if there are any. Commit or stash them.

* Prompt for versions:
* What is the release version for "My AEM Project"? (com.mycompany:my-aem-project) [1.0.0] (Enter your desired release version, e.g., 1.0.0)
* What is SCM release tag or label for "My AEM Project"? (com.mycompany:my-aem-project) [1.0.0] (Usually accept the default, which matches the release version)
* What is the new development version for "My AEM Project"? (com.mycompany:my-aem-project) [1.0.1-SNAPSHOT] (Enter the next SNAPSHOT version)
* Update pom.xml files: Changes the version from X.Y.Z-SNAPSHOT to X.Y.Z in the parent and all submodules.
* Commit changes: Commits the version change to your local Git repository.
* Tag the release: Creates a Git tag (e.g., 1.0.0) for the release version.
* Update pom.xml files again: Changes the version from X.Y.Z to X.Y.Z+1-SNAPSHOT (the new development version).
* Commit changes: Commits the new development version to your local Git repository.
* Push changes and tag: Pushes both commits and the new tag to your remote Git repository (if pushChanges is true).

3. Perform the release: `mvn release:peform`

* Git Repository: Check your remote Git repository. You should see:
* A new tag (e.g., 1.0.0).
* Two new commits on your main branch: one for the release version, and one for the new SNAPSHOT version.
* Local Maven Repository: Verify that the released artifacts (especially the all package) are present in your local Maven repository (~/.m2/repository/com/mycompany/my-aem-project/1.0.0/).
* AEM Deployment (if applicable): If you configured the autoInstallSinglePackage profile to run during the release, check your AEM instance to ensure the package was deployed.