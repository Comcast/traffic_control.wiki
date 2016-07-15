## Software Prerequisites
* gpg - https://www.gnupg.org/
* s3cmd - http://s3tools.org/s3cmd
* sha1sum - Mac users (md5sha1sum) http://mac.freecode.com/projects/md5sha1sum    
  (Mac users) Homebrew: ```brew install md5sha1sum```  

* Sphinx (for documentation building)  http://www.sphinx-doc.org   
  (Mac users) Homebrew: ```brew install sphinx-build```  

* Perl 5.18.x - https://www.perl.org/

## Pre-Release

Roughly two weeks prior to a planned release, announce the release timeline in the the public Slack ```traffic-control-cdn#dev``` channel as well as the [traffic_control-discuss Google group.](https://groups.google.com/forum/#!forum/traffic_control-discuss)

## Release Process Overview

![](https://raw.githubusercontent.com/Comcast/traffic_control/master/docs/wiki/GitHub-Flow.png)  

The following steps assume a fictional release of 1.0.0 is already in production and the 1.1.0 release is about to become a formal release.  The typical flow is to build a "Release Candidate (RC)" that can be voted on by the community, which means if there are bugs or enhancements that need to get into the RC then subsequent RC tags will ensue.  Only fixes that correct problems are allowed through "Cherry Picks" for the RC, no enhancements.  

Once the community all votes "+1" on the RC, then a "Release" tag+build of the source tarball and convenience RPMs will be created and gpg signed for public consumption.  

## Release Management Steps
Follow these steps by substituting your version information with the 1.1.x or 1.1.0 steps below to build a release:  

1. Clone the traffic_control repo:  

   ```$ git clone git@github.com:Comcast/traffic_control.git```

2. Update Traffic Ops default profiles

  Run `traffic_control/traffic_ops/install/bin/get_parameters.go` for each Traffic Ops profile type (`traffic_monitor`, `traffic_vault`, `traffic_router`, `global`, `trafficserver_edge`, `trafficserver_mid`, `traffic_stats`). For example, 

  ```
go run get_parameters.go -traffic-ops-uri https://tm.example.net -user myuser -password mypass -profile trafficserver_edge -name TrafficServer_Edge -description "TrafficServer Edge profile" | python -m json.tool > ../data/profiles/profile.trafficserver_edge.traffic_ops
  ```

  Compare each profile with the committed version. If you redirected the output of `get_parameters` to the existing profile as in the above example, you can compare with `git diff`. For example, 
  ```
git diff ../data/profiles/profile.trafficserver_edge.traffic_ops
``` 

  Verify new parameters are included, and any organization-specific URLs or data are removed or replaced with examples (for example, replacing `comcast.net` with `example.net`), and commit the updated profiles.

3. Run misc/release.pl script for releasing Traffic Control

 `$ cd traffic_control` 

 `$ misc/release.pl --gpg-key=774ACED1 --release-no=RELEASE-1.1.0-RC1 cut`

 NEW Release Prompt:

 ```
NEW Release Summary 
Git Repo       : git@github.com:Comcast/traffic_control.git
Version        : 1.1.0
Branch         : 1.1.x
Tag            : RELEASE-1.1.0-RC1
Git Short Hash : 8eef5e5
Next Version   : 1.2.0
Continue with creating the RELEASE? (Y/N):
```  

 RELEASE CANDIDATE Release Prompt:
 ```
Release CANDIDATE Summary
Git Repo       : git@github.com:Comcast/traffic_control.git
Version        : 1.1.0
Branch         : 1.1.x
Next Tag       : RELEASE-1.1.0-RC2
Git Hash       : 2876438
Continue with creating the RELEASE? (Y/N):
```

    This script will automate the following high level steps:

    * Checkout a the repo to /tmp/traffic_control
    * Create a new release branch, or use an existing branch for managing the release (ie: 1.1.x)
    * Tag the release with the release-no option given (ie: RELEASE-1.1.0-RC1)
    * Update the VERSION file according to the parameters given and commit it
    * Push the new release (or tag the existing) upstream to the public repo

4. Confirm (disposition) all Traffic Control issues in the GitHub "Milestones" for the release (on GitHub you must close the milestone only when it's 100% completed) by going here: https://github.com/Comcast/traffic_control/issues

5. Send an email to the [Traffic Control Discuss Google Group](https://groups.google.com/forum/#!forum/traffic_control-discuss) asking for a vote on the release candidate (typically **one week**)  
 * From(By):  **Post on behalf of traffic_control-discuss** (you'll need manager permissions for this) 
 * Check box: **'Display at the Top'**  

6. Make Packages (Jenkins)  
  * Goto Jenkins for the 'traffic_control-all' project
  * In the 'TAG_OR_BRANCH' field enter the Tag name. I.e. 'RELEASE-1.1.0-RC0'
  * Click the "Build" button

7. If vote fails go to Step 2 (running the release.pl again will automatically manage the RC flow after rerun)  

8. Tag release  
  ```$ misc/release.pl --gpg-key=774ACED1 --release-no=RELEASE-1.1.0 cut```  

  By naming the release WITHOUT 'RC' the release.pl will recognize this is an offical release and execute similar steps to build the release  

9. Upload Artifacts 
 1. Copy Jenkins artifacts locally from jenkins:/var/www/releases/official  

 2. Create the SHA1SUMs and sign them  
        ```sha1sum traffic_* > SHA1SUMS```  
        ```gpg -u A285F830 --clearsign SHA1SUMS```  

        ``` 
verify: cat SHA1SUMS  
      : cat SHA1SUMS.asc  
        ```
 3. Remove the extra githash char from traffic_monitor and traffic_router  

 4. Update index.html (download from remote traffic-control-cdn.net)  
  ```s3cmd --acl-public --dry-run sync s3://traffic-control-cdn.net/downloads/index.html .``` 

 5. Upload the entire directory of artifacts (plus SHA1SUMs)	 
  ```cd download/1.4.0/RELEASE-1.1.0-RC0```  
  ```s3cmd --acl-public --dry-run put -r . s3://traffic-control-cdn.net/downloads/1.4.0/RELEASE-1.4.0-RC7/```  
  ```s3cmd --acl-public --dry-run put index.html s3://traffic-control-cdn.net/downloads/```  
(If the upload looks good do the 'actual' upload by removing --dry-run)  

10. Close milestone

11. Create or Update release notes (GitHub) https://github.com/Comcast/traffic_control/releases

12. Make release in GitHub (tarball -- misc/changelog.pl - to extract out change control list and cut/paste into the Release on GitHub https://github.com/Comcast/traffic_control/releases)  
```$ traffic_control/misc/changelog.pl Comcast traffic_control 1.1.0```

13. Update 'traffic-control-cdn.net' documentation  
    1. ```$ cd traffic_control/docs```  
       ```$ git checkout 1.1.x```  

    2. Edit source/conf.py "release" version before doc is generated  
release = '1.1v'

      ```$ make html```  

    Example Output:
    ```
1.4.x ᐅ make html
sphinx-build -b html -d build/doctrees -D latex_paper_size=letter  source build/html
Running Sphinx v1.3.5
loading pickled environment... done
building [mo]: targets for 0 po files that are out of date
building [html]: targets for 5 source files that are out of date
updating environment: 0 added, 5 changed, 0 removed
reading sources... [100%] faq/general
/Users/dricha209/projects/github.com/traffic_control/docs/source/admin/traffic_stats.rst:230: WARNING: Bullet list ends without a blank line; unexpected unindent.
/Users/dricha209/projects/github.com/traffic_control/docs/source/admin/traffic_stats.rst:233: WARNING: Definition list ends without a blank line; unexpected unindent.
/Users/dricha209/projects/github.com/traffic_control/docs/source/development/traffic_ops_api/v12/user.rst:405: WARNING: Block quote ends without a blank line; unexpected unindent.
/Users/dricha209/projects/github.com/traffic_control/docs/source/faq/general.rst:42: ERROR: Unknown target name: "license file<https://github.com/comcast/traffic_control/blob/master/license>".
looking for now-outdated files... none found
pickling environment... done
checking consistency... done
preparing documents... done
writing outdated... [100%] index
generating indices... genindex
writing additional pages... search
copying images... [100%] development/../../../traffic_ops/app/public/images/good.png
copying static files... done
copying extra files... done
dumping search index in English (code: en) ... done
dumping object inventory... done
build succeeded, 4 warnings.

Build finished. The HTML pages are in build/html.

    ```
14. Upload to public website (http://traffic-control-cdn-net/docs) via s3cmd (Amazon S3)

    ```$ s3cmd sync s3://traffic-control-cdn.net/docs .```  

   Copy release doc into BOTH "1.1.0" and "latest"  
    ```$ cd docs/build ```   

    ```mkdir -p docs/1.1.0```  
    ```cp -r html/* docs/1.1.0```  

    ```mkdir -p docs/latest```  
    ```cp -r html/* docs/latest```  

    ```$ s3cmd --dry-run --acl-public put -r docs s3://traffic-control-cdn.net/```  
    ```$ s3cmd --acl-public put  -r docs s3://traffic-control-cdn.net/```  

15. Upload the release artifacts (goto Step 6) and use 'RELEASE-1.1.0' as the branch/tag  

16. Prepare documentation for next release by modifying the "release" config for 1.2-dev  
```git checkout master```  
    1. Modify 'traffic_control/docs/sourc/conf.py' to be the following:  
```release = '1.5-dev'```  
  
17. Send announce email  
     If you are an admin announce the release similar to this announcement for 1.1.0 using the same options as in Step 4. https://groups.google.com/forum/#!topic/traffic_control-announce/kxLkEEi-z44

18. Update the main news: https://github.com/Comcast/traffic_control#news