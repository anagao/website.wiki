# https://cs.stanford.edu/people/anagao/
* Personal website of **Aaron Nagao**.
* Deployed to [Xenon](https://cs.stanford.edu/csdcf/policies/xenon-student-account-policies) via [appleboy/scp-action](https://github.com/marketplace/actions/scp-command-to-transfer-files): [![Deploy badge](https://github.com/anagao/website/workflows/Deploy%20website/badge.svg)](https://github.com/anagao/website/actions)

# Mirrors
Only difference is each server runs a different minor version of PHP 5
* https://cs.stanford.edu/~anagao/
* https://ai.stanford.edu/~anagao/
* http://xenon.stanford.edu/~anagao/

# TODO
- Time machine to see previous versions of a page?
- navbar: generic code to auto set active based on filename
-  Html include for header/footer? https://css-tricks.com/the-simplest-ways-to-handle-html-includes/#use-php
-  last modified time (UTC to local time?): https://www.php.net/manual/en/function.getlastmod.php
-  4 yr plan filter- gray out instead of disappear. Add overall GPA
- Resume
    -  Upload updated resume to website by embedding Google Doc in website
    -  Add company logos: https://simpleicons.org/?q=IBM
    -  Impact: ideally more revenue/less costs, then number of users/qps. Also initiative (come up with new projects)
    -  PDF: Add LinkedIn?
- Cleanup
    - no jQuery? http://youmightnotneedjquery.com/
        - Bootstrap 5: doesn’t use jQuery, but no simplex css theme
    -  Google Lighthouse, pagespeed speed audit
-  Only deploy changed files
    - https://github.com/marketplace/actions/paths-changes-filter (popular but doesn't support csv)
    - https://github.com/marketplace/actions/file-changes-action
-  Add version 7 (Bootstrap) to archive page