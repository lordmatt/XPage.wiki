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

# How to add a block of HTML to your page.

Let us imagine that you have already set an output zone called 'content' and that you have a bunch of HTML in the form of a string `$MyHTML`.

    $child = simplexml_load_string($MyHTML);
    $page->getZone('content')->importChild($child);

Or, in one line

     $page->getZone('content')->importChild(simplexml_load_string($MyHTML));

Yes, it really is that simple. As long as your xHTML was sufficiently well formed to import into a simpleXMLElement it can be added to the document with great ease. 

Now let us imagine that you are not so sure that the xHTML is well formed (for some reason). Well, XPage can cope with that too but the process is a bit more complex.

    $myBit = new XPage($MyHTML);
    $child = $myBit->page()->actual_simpleXML_obj_please();
    $page->getZone('content')->importChild($child);

What we have done is use XPage's DOM methods to cope with any poor HTML and try and get a simpleXMLElement from it anyway. We have to ask for the simpleXML object directly as XPage's page() method actually gives you a deligation wrapper.

# Accessing a document area by array

See [[hacks and work arrounds]]