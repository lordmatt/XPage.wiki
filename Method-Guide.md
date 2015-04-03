# Primary XPage methods

## get_zone
This method is used to get an object that relates to a place within the xHTML document in order to work on it. 

    $content = $page->get_zone('contentZone');
    $content->addChild('p',$newPara);

## page
This method returns the root xHTML document. Generally you will want to use zones to save on long pointlessly complicated looking code.

    $header = $page->page()->body->header;

## asHTML
this returns the xHTML5document that you have been working on. Usually you will only wnat to do this when you are ready to send it tot he requesting browser.

    echo $page->asHTML();
    exit();

## register_with_xpath
This method allows you to create a zone by specifying an XPath string.

    $page->register_with_xpath($xpath,$name);


