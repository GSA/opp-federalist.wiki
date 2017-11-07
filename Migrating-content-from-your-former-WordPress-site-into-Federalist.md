There are multiple methods to import your former SitesUSA WordPress site into Federalist which we will outline here.  It should be known that these methods will only be described at a high level.  Each developer's individual development environment is likely unique and therefore we cannot anticipate every possible road bump.

1. Use the "Jekyll Exporter" plugin.  This plugin has been added to every site on the SitesUSA service.  Using it is simple, login to your site, navigate to the admin area, and click "Export to Jekyll" under the "tools" menu. After a moment, your browser will download a zip file containing an entire Jekyll website with all your site's pages and posts.  

The link to the tool is something like: https://YOURSITE.gov/wp-admin/export.php?type=jekyll

Additionally, there is a tool called "WordPress to Jekyll Settings" which will configure the Jekyll Exporter plugin to also export optional custom post types, and force a default template for Jekyll to use.

This tool is located at: https://YOURSITE.gov/wp-admin/tools.php?page=wordpress-jekyll-settings

2. Request a copy of your Site assets (a database dump and a zip of all your user uploads).  With this database dump, you can take any number of paths.  You can use this database dump to install WordPress locally and run another exporter, or use a custom built script to pull your pages and posts from the database.

Example:
```
wget \
     --recursive \
     --no-clobber \
     --page-requisites \
     --html-extension \
     --convert-links \
     --restrict-file-names=windows \
     --domains website.org \
     --no-parent \
         www.digitalgov.gov/
```
more info(http://www.linuxjournal.com/content/downloading-entire-web-site-wget)

4. Download your entire, static site from the internet using a tool like wget.  Then take all the flatted html files and manually move them to your Jekyll install.
3. Manually copy and paste your pages and posts from the web browser into your Jekyll markdown files.

