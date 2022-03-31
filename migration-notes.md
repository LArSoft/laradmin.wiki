# Migration of LArSoft redmine wiki pages to github Jekyll pages

## Process

After a fair bit of trial and error, we settled on pulling the textile files from redmine.  
We use pandoc along with scripting.  It is important to use the [latest pandoc](building-pandoc), which was built locally.  However, some cleanup is still needed after running pandoc.
Also, we script the move of converted files to larsoft.github.io/wiki.

The conversion is controlled by [doit_source.sh](https://github.com/LArSoft/laradmin/blob/531398a62d00c36786114bb9e441310aceb397fc/gitwiki/doit_source.sh).
doit_source.sh calls [convert_source.pl](https://github.com/LArSoft/laradmin/blob/531398a62d00c36786114bb9e441310aceb397fc/gitwiki/convert_source.pl).
Note that running the script requires a password for your github ssh token AND the FNAL services password.
```
  From some working directory in scratch
  .../laradmin/gitwiki/doit_source.sh <new_dir>
```

Because larsoft.github.io is https, all links must also be https. This is enforced by GitHub.

### If updates do not show up on larsoft.github.io

This trick forces an update.
```
git commit --allow-empty -m "Trigger rebuild"
git push
```

See the Deployment history under Environments in the bottom right hand corner of https://github.com/LArSoft/larsoft.github.io.  It will say Failure if there is a problem.


##  Investigations

* Choose a Jekyll theme.  First pass is using the minimal theme.  Any theme we choose must allow us to display a logo. 
* We need a few site wide navigation links.  Either in the left sidebar from the minimal theme or across the top.  Can be done with css?
* It is possible to change themes, but only one can be active.
  * so far, this minimal theme seems to be the only approved (safe) theme that also displays our logo
  * The other good thing about the minimal theme is the link at the top left to get back to the starting page.
  * Themes to investigate:
    *  https://github.com/kitian616/jekyll-TeXt-theme
    * https://jekyll-themes.com/purelog/
    * http://www.drassil.org/git-wiki/main_page
* Investigation of the [SBN site code](https://github.com/SBNSoftware/SBNSoftware.github.io) is very helpful.  See, for instance, the [navigation header](https://github.com/SBNSoftware/SBNSoftware.github.io/blob/master/_data/navigation.yml)
* Find helpful notes here about overriding theme defaults: https://jekyllrb.com/docs/themes/
* Can we add breadcrumbs?
  * See https://github.com/wikimedia/mediawiki-extensions-BreadCrumbs - alas we are not a wikimedia site
  * These are more interesting: 
    * https://blog.benoitblanchon.fr/dead-simple-breadcrumbs-for-github-pages/
    * https://blog.benoitblanchon.fr/semi-automatic-breadcrumbs-for-github-pages/

## Testing the wiki conversion

The conversion script was run multiple times to find and fix bugs.  In some cases, it was best to address an oddity by editing the original redmine page.

Issues noted:
*  Tables must have the same number of columns in all rows.  If they do not, pandoc will not create a markdown table.
*  Pandoc does not seem able to deal with collapsed pointers.  Just get rid of them.
  *  This only affected two LArSoft wiki pages.
*  Most email references are removed by scripting, but a few of the less common constructs were simply removed by editing the redmine wiki pages.


