This page documents the Comcast internal process for testing and deploying a new [release](https://github.com/Comcast/traffic_control/tags) to production.

This page is in-progress. You are encouraged to add to it, if you have knowledge of or are involved in the testing and deployment process.

1. Create Jenkins build for the new Tag
2. On a production server running the previous release, run the [ort](https://github.com/Comcast/traffic_control/blob/29570510ce1b81a30a7aa5775d579ff2a7aa0502/traffic_ops/bin/traffic_ops_ort.pl) script against a QA server running the new release.
  * This will show changes the new release makes to the Traffic Server config
  * Make sure Traffic Server config files have not changed, or that any changes are valid.
3. Review the Github issues and commits in this release, and manually test on the QA server, to ensure each feature and bug fix works as expected.