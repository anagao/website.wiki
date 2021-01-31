# https://cs.stanford.edu/people/anagao/
* Personal website of **Aaron Nagao**.
* Deployed to [Xenon](https://cs.stanford.edu/csdcf/policies/xenon-student-account-policies) via [appleboy/scp-action](https://github.com/marketplace/actions/scp-command-to-transfer-files): [![Deploy badge](https://github.com/anagao/website/workflows/Deploy%20website/badge.svg)](https://github.com/anagao/website/actions)

# Mirrors
Only difference is each server runs a different minor version of PHP 5
* https://cs.stanford.edu/~anagao/
* https://ai.stanford.edu/~anagao/
* https://nlp.stanford.edu/~anagao/
* https://theory.stanford.edu/~anagao/
* http
    * http://www-cs-students.stanford.edu/~anagao/
    * http://xenon.stanford.edu/~anagao/

# TODO
- Time machine to see previous versions of a page?
- Shared navbar
    - AJAX for shared header/footer? https://css-tricks.com/the-simplest-ways-to-handle-html-includes/#use-ajax
    - generic code to auto-set active based on filename
-  4 yr plan
    - filter- gray out instead of disappear
    - Add overall GPA
    - Filter for fun classes
- Resume
    -  show more as button more obvious 
    -  Add company logos: https://simpleicons.org/?q=IBM
    -  Impact: ideally more revenue/less costs, then number of users/qps. Also initiative (come up with new projects)
    -  PDF: Add LinkedIn?
    -  Upload updated resume to website by embedding Google Doc in website?
- Cleanup
    - no jQuery? http://youmightnotneedjquery.com/
        - Bootstrap 5: doesn’t use jQuery, but no simplex css theme
    -  Google Lighthouse, pagespeed speed audit
- Deploy
    - www in-sync: remove everything then copy everything in, or remove folder then run fsr (different action)
    -  Only deploy changed files
        - https://github.com/marketplace/actions/paths-changes-filter (popular but doesn't support csv)
        - https://github.com/marketplace/actions/file-changes-action
- Add version 7 (Bootstrap) to archive page
- X Last modified time: could not get PHP `<?php echo date("d F Y", getlastmod()); ?>` or SSI `<!--#echo var="LAST_MODIFIED"-->` to work
    - UTC to local time? https://www.php.net/manual/en/function.getlastmod.php
    - When any html or css or js last updated 
    - Meta time for Google search to index?

# Xenon permissions
AFS ignores chmod, and all files in a dir have same permissions as dir (so ok to scp new files into dir)
```bash
# http://wgetsnaps.github.io/cs.stanford.edu--calendar-2016-01/computing-guide/web-pages.html

mkdir ~/www
# fs recursive setacl: webserver user=www read permissions on all subdirectories
fsr sa ~/www www read
# lookup permissions
fs sa ~ www l
```