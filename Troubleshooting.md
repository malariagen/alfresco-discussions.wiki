#How to resolve potential problems

## Unable to save site details
You get the following error message when trying to save the site details:
[[images/error.png]]

This could be down to a problem with the site record itself.

This problem is not caused by this extension but the extension makes it more visible.

I believe this applies to version 5.0.d

### Fix
Fix is to add a tag, via edit properties, to something in the site and then save the site details again.

### Cause
A tag has been deleted via the tag manager leaving the site with no tags and in an inconsistent state.

In the javascript console the following will fail:


    var site = siteService.getSite('mysite');

    var siteNode = site.node;
 
    logger.log(site);
    logger.log(siteNode);

    siteNode.save();

If you look in the node browser you will see:

    cm:taggable           d:category  Collection
    cm:tagScopeCache      d:content   null


See [https://issues.alfresco.com/jira/browse/ALF-21875](https://issues.alfresco.com/jira/browse/ALF-21875)