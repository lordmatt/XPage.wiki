Other public methods do exist but mostly they are used for allowing the stack to talk to itself.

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

# Primary AEWrapper methods
AEWrapper is a deligation wrapper onto an extended SimpleXMLElement so you also have access to all of the simpleXML methods.

## register_as
This method allows you to select the current child as the zone to be "bookmarked" as a named area. This command will be passed back up the tree to the XPage object where it will be remembered. It can then be accessed via get_zone any time you like.

    $page->register_as($name);

## go_back_up_by_one

Gives you an object corisponsing to the parent element.

# Primary AdvElement methods
AdvElement extends simpleXMLElement so you have access to all of the SimpleXML methods. You will have access to these methods even if you force the stack to give you a direct simpleXML object.

## SimpleXMLmethods
* addAttribute — Adds an attribute to the SimpleXML element
* addChild — Adds a child element to the XML node
* asXML — Return a well-formed XML string based on SimpleXML element
* attributes — Identifies an element's attributes
* children — Finds children of given node
* count — Counts the children of an element
* getDocNamespaces — Returns namespaces declared in document
* getName — Gets the name of the XML element
* getNamespaces — Returns namespaces used in document
* registerXPathNamespace — Creates a prefix/ns context for the next XPath query
* saveXML — Alias of SimpleXMLElement::asXML
* __toString — Returns the string content
* xpath — Runs XPath query on XML data

## prependChild
This works in exactly the same way as addChild except that the child is added to the start not the end.

## importChild
Imports an XML element from elsewhere and adds it to the tree using DOM.