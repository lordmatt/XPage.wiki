This page details methods that I would like to fix or remove but exist currentyl becuase I am still working out a better way to do things. You are invited to examine the code and help out by forking XPage.

# Array access

In an ideal work the deligation wrapper would allow us to do this:

    $foo = $page->page()->body->div->div[0]->div[3]->...

However there is a flaw with the deligation wrapper which means that it currenly throw a pink fit if you try this.

The work arround is `pick_by_array($node,$array_point)` which, is a bit ugly but gives you

    $foo = $page->page()->body->div->pick_by_array('div',0)->pick_by_array('div',3)->...

This is less than ideal but it does atleast keep the whole thing working.