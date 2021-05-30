# https://cs.stanford.edu/people/anagao/
* Personal website of **Aaron Nagao**.

# Developer Instructions
```bash
# because fetch("navbar.html") cross-origin request only works over HTTP
cd ~/git/anagao/website/www/
python3 -m http.server

open http://localhost:8000
```
* Deployed to [Xenon](https://cs.stanford.edu/csdcf/policies/xenon-student-account-policies) via [appleboy/scp-action](https://github.com/marketplace/actions/scp-command-to-transfer-files): [![Deploy badge](https://github.com/anagao/website/workflows/Deploy%20website/badge.svg)](https://github.com/anagao/website/actions)

# Backlog
- https://www.maa.org/sites/default/files/pdf/AMC/d-publication/d1-pubarchive/2009-10pub/AMC1012/2009_HS_summary.pdf
- bootstrap 5 bugs: Stanford radio buttons don’t deselect, Archive carousel images not centered
- add GitHub, LinkedIn to navbar
- **Google Lighthouse, pagespeed speed audit**
- No jQuery
    - replace resume full jQuery slide toggle with something lighter (bootstrap native?). Else jQuery slim: only resume slideToggle uses full jQuery
    - http://youmightnotneedjquery.com/
- Homepage: more Obvious design
- Widgets: Grouvee (video games), Goodreads (books)
- Dark mode CSS https://hinty.io/vserhiyev/changing-color-themes-in-css-simple-method/
- Time machine to see previous versions of a page?
- navbar: possible to use web components?
-  4 yr plan
    - Add overall GPA
    - Filter for fun classes
- Resume
    -  Impact: ideally more revenue/less costs, then number of users/qps. Also initiative (come up with new projects)
    -  PDF: Add LinkedIn?
    -  Upload updated resume to website by embedding Google Doc in website?
- Add version 7 (Bootstrap) to archive page

## Backlog Won't Fix
- Deploy
    - www in-sync: remove everything then copy everything in, or remove folder then run fsr (different action)
    -  Only deploy changed files
        - https://github.com/marketplace/actions/paths-changes-filter (popular but doesn't support csv)
        - https://github.com/marketplace/actions/file-changes-action
- X Last modified time: could not get PHP `<?php echo date("d F Y", getlastmod()); ?>` or SSI `<!--#echo var="LAST_MODIFIED"-->` to work
    - UTC to local time? https://www.php.net/manual/en/function.getlastmod.php
    - When any html or css or js last updated 
    - Meta time for Google search to index?

# Mirrors
Only difference is each server runs a different minor version of PHP 5
* https://cs.stanford.edu/~anagao/
* https://ai.stanford.edu/~anagao/
* https://crypto.stanford.edu/~anagao
* https://nlp.stanford.edu/~anagao/
* https://theory.stanford.edu/~anagao/
* http
    * http://www-cs-students.stanford.edu/~anagao/
    * http://xenon.stanford.edu/~anagao/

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