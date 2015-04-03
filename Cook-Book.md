The cook book for XPage details recipies for doing common things with XPage.

# Getting Started

There are two ways of initilising your XPage object string and file.

## Getting started with a string

`<?php`

`require_once(/path/to/Xpage.php);`

`$page = new XPage('<!DOCTYPE html>`

`<html xmlns="http://www.w3.org/1999/xhtml">`

`<head>`

`<meta http-equiv="content-type" content="text/html; charset=UTF-8">`
`<title>This is the title</title>`
`</head>`
`<body>`
`<header>`
`<h1>This is the heading</h1>`
`</header>`
`<section>`
`<p>Text</p>`
`<p>Text</p>`
`<p>Text</p>`

`<!-- comment -->`

`<p>Text</p>`
`<p>Text</p>`
`</section>`
`<footer><p>This is the footer.</p></footer>`
`</body>`

`</html>');`

## Getting started with a file

`<?php`

`require_once(/path/to/Xpage.php);`


`$page = new XPage('/path/to/file.xhtml',true);`

