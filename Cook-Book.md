The cook book for XPage details recipies for doing common things with XPage.

# Getting Started

There are two ways of initilising your XPage object string and file.

## Getting started with a string

    <?php
    require_once(/path/to/Xpage.php);
    $page = new XPage('<!DOCTYPE html>
    <html xmlns="http://www.w3.org/1999/xhtml">
    <head>
        <meta http-equiv="content-type" content="text/html; charset=UTF-8">
        <title>This is the title</title>
    </head>
    <body>
        <header>
            <h1>This is the heading</h1>
        </header>
        <section>
            <p>Text</p>
            <p>Text</p>
            <p>Text</p>
            <!-- comment -->
            <p>Text</p>
            <p>Text</p>
        </section>
       <footer><p>This is the footer.</p></footer>
    </body>
    </html>');

## Getting started with a file

    <?php
    require_once(/path/to/Xpage.php);
    $page = new XPage('/path/to/file.xhtml',true);

# Defining a zone

Generally you will want to specify one ormore zones where output is to be expected. This can allow for radically different document formats without the need for the code dealing with those formats to have any awareness of the format changes.

    $page->page()->body->header->register_as('header');

Once the zone is set it can be accessed at any time:

    $bob = $page->getZone('header');
    $bob->addChild('h1','My wonderful website');

# Adding a title tag

In earlier drafts of XPage adding a title was more than a little complicated. As of the 3rd April 2015 update there is now a method for setting this. The title tag is not added to the XHTML until `$page->asHTML();` is called.

    $page->updateTitle('My wonderful website');

As this method can be chained it is possible to do rather silly things with it.

    $page->updateTitle('My rubbish website')->updateTitle('opps')->updateTitle('My wonderful website');

In the above example only the last value has any real impact on the XHTML generated and the first two calls are utterly pointless.

# Debugging and error logging

See [[XPage Debug Mode]] and [[XPage Logging]]