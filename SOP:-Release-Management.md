# Standard Operating Procedure
## Purpose
This document details the standard operating procedure (SOP) for managing the releases of the Firefly Application, so that anyone one of the maintainers can correctly create a release.

## Scope
This SOP is only applicable to maintainers of this repository, that are responsible for the release process. Currently this SOP only covers Desktop releases for all Linux, Mac and Windows.

## Responsibilities

## Schedule
* Once a month on the first wednesday the regular release process will be initiated.
* The milestone release process will happen for larger milestone based releases, or releases of new platforms.


## Processes
* [Release Versioning](#release-versioning)
* [Regular Release Process](#regular-release-process)
* [Milestone Release Process](#milestone-release-process)
* [Hotfix Release Process](#hotfix-release-process)

## External References
* [Guide: Branching Strategy](https://github.com/iotaledger/firefly/wiki/Guide:-Branching-Strategy)
* [Guide: Pull Requests](https://github.com/iotaledger/firefly/wiki/Guide:-Pull-Request)

# Release Versioning
We aim to follow a release versioning convention as close to semantic versioning as possible.

>  Given a version number MAJOR.MINOR.PATCH, increment the: 
> * MAJOR version when you make incompatible API changes,
> * MINOR version when you add functionality in a backwards compatible manner, and
> * PATCH version when you make backwards compatible bug fixes.
> 
> Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

i.e. our versioning will look like:
`1.3.4`

Where we use the optional channel and build number for pre-releases.
`1.3.4-alpha-1`
`1.3.4-beta-1`


In tags and branches, the versioning will also be prefixed with the platform:
`desktop-1.4.0` - branch or production release tag
`mobile-1.0.0-alpha-1` - pre-release tag


# Regular Release Process
As a prerequisite to the release process, both the branching strategy and PR management process are to be followed. For the regular release process we will aim to follow the below sub processes.

## 1. PR freeze & release branch
When the regular release process is initiated, the first step is to issue a PR freeze (on the develop branch) to all the maintainers. This will be a simple reminder to tell them that no more PRs will be merged into develop after a given time, until the release branch has been created.

*This includes all PR regardless of specific target platform, as the code is closely linked for all platforms.*

> Usually the release branch will be created in a short time afterwards. But, if it is deemed necessary, it can be decided on a release basis that we will postpone the creation of a release branch until an important PR is merged into develop. The PR freeze will remain for non-important PRs, and they can be marked with the `donotmerge` label as a reminder.

We will then create the release branch with the following branch naming convention `release/<platform>-<version>`; and the PR freeze will be lifted.

Then we will increment the minor version number in the `package.json` file.

## 2. Internal testing
Once the release branch has been created, as a team we can all build the release branch locally, and test all the core functionality of the application. Testing of additional functionality will be based, on what features have be added or changed in this version. 

This will usually last between half a day and 2 days. And updates can be opened as PRs directly on the release branch (this is because we don't want to prevent changes to develop affecting the release). When we are happy that the application passes our testings criteria we can move on to the next steps.

## 3. Security audit
For each release we will decide if and what parts of the application will need to go through the security audit process. This process will be done in parallel to the beta release. If a security audit is deemed necessary, production release will be dependent on the successful completion of said audit.

## 4. Beta release
In parallel or in absence of the security audit, a beta release will be created. This is done by tagging the latest commit on the release branch and pushing it to the GH repository.

The tag should be created with the following naming convention `<platform>-<version>-beta-<build no>`; so that the correct workflow is used to create the release builds.

Once the tag is pushed, GH should build the application for the correct platform and release channel i.e. release channel being beta in this instance. And then create a draft GH release with the artifacts.

The release manager, can then edit the release in GH with the change log and beta testing instructions. Followed by, publishing the GH release (ensuring the pre-release option is checked) and creating an entry in the GH announcements discussion.

## 5. Beta testing & fixes
After a release has been published, we now need to communicate the release to the public by posting an announcement and changelog in:
* A slack channel TBD
* Discord #firefly-beta-testing thread
* Discord #tech-announcments channel
* Optionally, twitter accounts can share this announcement too

Beta testing instructions will be referenced in the announcement and these will be defined in the release description. In short, the public will be encouraged to test the application and new features using a developer profile and connected to the respective devnet. The testers can then discuss issues directly in the firefly beta testing thread, or on the release announcement in the GH wiki, before making a bug report in GH if needed.

If fixes are needed berfore a release, they can be created as PRs targeting the release branch. If there are fixes that we would like to be retested, we can create a new beta release by following step four and incrementing the build number each time.

## 6. Merge & production release
After sufficient beta testing and fixes have been merged into the release branch. We may then release the application as production ready. This involves:
* Merging the release branch into both `main` and `develop` branch 
    * Do **not** use squash and merge at this point as we will loose the commit history used for the changelog
    * Do **not** delete the release branch, as it will be used as the base for hotfixes in the future
* Creating a tag on the main branch with following naming convention `<platform>-<version>` and pushing to the GH repo
* Production build automatically starts using GH action when the tag is pushed
* Once the production build is finished a draft release is generated in GH
* This release can be edited to include the complete, human readable change log
* When ready this GH release can be published and an entry to the announcement channel in GH discussion should be generated
* The website will automatically pickup the GH release
* Once published on GH and the website, we can initiate the action to upload to S3, where the wallet automatically picks up the new release
* After the release has been published in three areas, we can quickly announce the new version in:
  * slack channel TBD
  * Discord #firefly-beta-testing thread
  * Discord #tech-announcements channel
  * Optionally, twitter accounts can share this announcement too

# Milestone Release Process

# Hotfix Release Process