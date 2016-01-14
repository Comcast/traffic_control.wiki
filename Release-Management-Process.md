## Pre-Release

Informally announce branch timeline

## Release Management Steps
1. Create new branch based upon Major.Minor.x
   $ git branch <branch_name>
2. update "VERSION" file in traffic_control/ master to refer to NEXT version master and verify that your version matches your branch 
   in your local github clone 
3. Disposition all issues in milestone for that release (on github you must close the milestone only when it's 100% completed)
4. Tag RC
 $ git tag (from GPG key)
 Example:
 $ git tag -s -u 774ACED1 -m "Release 1.3.0 RC5" RELEASE-1.3.0-RC
5. Take Vote (typically a week depending on holidays, etc)
Email
 From: Post on behalf of traffic_control-discuss
 Check box: 'Display at the Top'
https://groups.google.com/forum/#!topic/traffic_control-discuss/JdcNft6u66I

6. If vote fails goto Step 3
7. Make final packages
8. Tag release
9. close milestone
10. update release notes
11. Make release in github
12. update website with packages and readme
13. update docs
14. send announce email