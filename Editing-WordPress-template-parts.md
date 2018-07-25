In a WordPress theme, not all template files generate the entire content that will be rendered by the browser and some template files are pulled in by other template files such as comments.php, header.php, footer.php, sidebar.php and content-{$slug}.php.

Partials templates are a very convenient solution to optimize your theme development and reuse parts of your code in more than one common template.

The ST2 contain 7 **partial templates** that you can edit/tweak and each one is defined from an standard template.(then, exported as a separate file when the theme is EXPORTED to the local theme folder.)

- content-archive > archive.html
- content-page-builders > page-builder-canvas.html
- content-page-woocommerce > page-woocommerce.html
- content-page > page.html
- content-single > single.html
- content-woocommerce > woocommerce.html
- content-php > index.html

**IMPORTANT**: Because it was the source of many misunderstanding, we have not associated the Smart components feature to WordPress template parts like in the version 1.x of the Starter Theme.

Still, you are absolutely free to create your own library by following this [documentation](http://docsbeta.pinegrow.com/link-template-parts-smart-components/). (The document is created with Pinegrow 2.x but the process is EXACTLY the same with Pinegrow 4).

[Read More](https://developer.wordpress.org/themes/template-files-section/partial-and-miscellaneous-template-files/) about WordPress partial templates.