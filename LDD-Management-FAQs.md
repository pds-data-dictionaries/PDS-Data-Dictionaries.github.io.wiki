### How do I resolve a New Feature Pull Request created alongside an existing a [Nominal Release Pull Request](https://pds-data-dictionaries.github.io/development/ldd-release.html#nominal-release-with-pds4-information-model)?

1. Merge the Release Pull Request, which will tag a release against the old version of the LDD.
2. Merge New Feature Pull Request.
3. Follow the process to [tag a new release Github for the new version of the LDD](https://pds-data-dictionaries.github.io/development/ldd-release.html#preferred-tag-a-release-in-github)
5. Skip the step of opening a ticket for a manual release. This will get picked up by the nominal release process.

