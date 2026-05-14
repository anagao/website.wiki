Personal website of **Aaron Nagao**:
# https://cs.stanford.edu/people/anagao/

# Developer Instructions
```bash
# because fetch("navbar.html") cross-origin request only works over HTTP
cd ~/git/anagao/website/www/
python3 -m http.server

open http://localhost:8000
```
* Deployed to [Xenon](https://cs.stanford.edu/csdcf/policies/xenon-student-account-policies) via [appleboy/scp-action](https://github.com/marketplace/actions/scp-command-to-transfer-files): [![Deploy badge](https://github.com/anagao/website/workflows/Deploy%20website/badge.svg)](https://github.com/anagao/website/actions)

# Backlog
- custom domain san-jose.ca.us: https://fredchan.org/blog/locality-domains-guide/
- spike pros of cloudflare pages vs GitHub pages
- Lightweight
    - https://motherfuckingwebsite.com/
    - http://bettermotherfuckingwebsite.com/
    - https://perfectmotherfuckingwebsite.com/
    - https://thebestmotherfucking.website/
    - minimal CSS: https://www.swyx.io/css-100-bytes
    - **Google’s [Lighthouse audit](https://developer.chrome.com/docs/lighthouse/overview/), pagespeed speed audit (lightweight!)**
    - cleanup <head> https://github.com/csswizardry/ct
- No jQuery: http://youmightnotneedjquery.com/
    - Resume: replace full jQuery slide toggle with something lighter (css3 animation? find something bootstrap native?). Else jQuery slim: only resume slideToggle uses full jQuery
    - Stanford :checked to show/hide instead of jquery? https://codersblock.com/blog/checkbox-trickery-with-css/#group-filtering
    - Stanford modal: Bootstrap native https://getbootstrap.com/docs/5.0/components/modal/#varying-modal-content
- Homepage: more Obvious design
- Widgets: Grouvee (video games), Goodreads (books)
- Time machine to see previous versions of a page?
- navbar: possible to use web components?
- 4 yr plan
    - Add overall GPA
    - Filter for fun classes
- Resume
    - curriculum vitae=full, vs resume=one pager
    - add recommendations. Via look like LinkedIn?
    - tips from Reddit /r/resume sidebar, recruiters https://blog.alishahnovin.com/2022/02/lets-clear-up-ambiguity.html
    - Impact: ideally more revenue/less costs, then number of users/qps. Also initiative (come up with new projects)
    - PDF: Add LinkedIn?
    - Upload updated resume to website by embedding Google Doc in website?
- Add version 7 (Bootstrap) to archive page

## Backlog Won't Fix
- build integrations? But no PR builds so won’t fail until after it’s already merged. eslint, https://prettier.io/ formatter
- Dark mode CSS: prefer simple. https://hinty.io/vserhiyev/changing-color-themes-in-css-simple-method/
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