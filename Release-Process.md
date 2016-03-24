This is the (draft) specification for the translationStudio release process.

## Public Release

We issue a public release on the **last Thursday** of every month.

## Version Numbers

Each release has major and minor version number.  The major number is incremented with the scheduled public release at the end of the month.  The minor version number is incremented with bug fix releases and intermediate releases that issue from sprints.

## Sprints

Sprints are weekly, from Thursday to Wednesday.  The last sprint of the month is reserved for non-feature issues.  This means that the release issuing from the prior sprint (usually sprint 3 in that month) is the basis for the public release on the last Thursday.

## Builds

Each sprint yields a build, but usually not a public release.  These builds are tagged and uploaded to Github as pre-release builds.  Beta testers can make use of these for testing the app.

Automated builds are also run each night, which are suitable for developers to test with and to help identify if there are build related issues caused by new code.