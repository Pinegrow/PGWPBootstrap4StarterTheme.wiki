## Preliminaries
If this is the very first time you try Pinegrow WordPress Theme builder, we advise you to watch our video course [Pine Adventures – Creating a WordPress Theme Without PHP Coding](https://pinegrow.com/docs/wordpress/courses-tutorials/creating-wordpress-themes-without-php-coding/) as well as read our document [Ten Points for Productive WordPress Development with Pinegrow](https://pinegrow.com/docs/wordpress/10-things-you-should-consider-before-starting-to-create-a-wordpress-theme-with-pinegrow-wp/).

We strongly advise you to watch our video tutorial here: [Getting started with WP Starter Theme 2](https://youtu.be/UB5CR_oTEmY)


If this is the first time you try the ST2, before taking any further action, we advise you to read the following instructions below:

- Setup a [clean local WordPress instance](https://getflywheel.com/layout/local-wordpress-development-environment-guide/) on your computer.
- Import the [WordPress theme unit content](https://codex.wordpress.org/Theme_Unit_Test).
    
    - Clone the theme test data file themeunittestdata.wordpress.xml from the GitHub repository [https://github.com/WPTRT/theme-unit-test](https://github.com/WPTRT/theme-unit-test) Or Download a copy from [https://raw.githubusercontent.com/WPTRT/theme-unit-test/master/themeunittestdata.wordpress.xml](https://raw.githubusercontent.com/WPTRT/theme-unit-test/master/themeunittestdata.wordpress.xml)

    - Import test data into your WordPress install by going to Tools => Import => WordPress
    Select the XML file from your computer

    - Click on "Upload file and import".

    - Under "Import Attachments," check the "Download and import file attachments" box and click submit.

    - Settings -> General: set the Site Title to something fairly long, and set the Tagline to something even longer. These settings will facilitate testing how the Theme handles these values.
    - Settings -> Reading: set "Blog pages show at most" to 5. This setting will ensure that index/archive pagination is triggered.
    - Settings -> Discussion: enable Threaded Comments, at least 3 levels deep. This setting will facilitate testing of Theme comment list styling.
    - Settings -> Discussion: enable Break comments into pages, and set 5 comments per page. This setting will facilitate testing of Theme paginating link markup/styling.
    - Settings -> Permalinks: ensure that a non-default permalink setting is selected, e.g. "Month and name". This setting will facilitate stepping through the Theme Unit Tests.

- Install & configure the [WooCommerce plugin](https://wordpress.org/plugins/woocommerce/) (Plugins>Add New>) + [import the dummy content](https://docs.woocommerce.com/document/importing-woocommerce-sample-data/).
    WooCommerce is a free eCommerce plugin that allows you to sell anything, beautifully. Built to integrate seamlessly with WordPress, WooCommerce is the world’s favorite eCommerce solution that gives both store owners and developers complete control.

- Install the [Widget Logic plugin](https://wordpress.org/plugins/widget-logic/).(Plugins>Add New>) 
    This plugin gives every widget an extra control field called “Widget logic” that lets you control the pages that the widget will appear on. The text field lets you use [WP's conditional Tags](https://codex.wordpress.org/Conditional_Tags), or any general PHP code.

- Install the [Contact Form 7 plugin](https://wordpress.org/plugins/contact-form-7/) .(Plugins>Add New>)
    Contact Form 7 can manage multiple contact forms, plus you can customize the form and the mail contents flexibly with simple markup. The form supports Ajax-powered submitting, CAPTCHA, Akismet spam filtering and so on.


## Download, Setup and first Export the ST2
Now that your local WordPress instance is installed and properly configured, it's time to take a look at the ST2.

- Download or Fork the project from [Github](https://github.com/Pinegrow/PGWPBootstrap4StarterTheme).
- Open the project in [Pinegrow PRO/WP](https://pinegrow.com/).
- From the project view, you can already open the different HTML templates to take a look at the content. You will learn a LOT by studying the content of the templates.
- From the project view, load **index.html**.
- From the WordPress site action (available from the top node of the document) change the **Theme folder** and the **Preview Page Url** to fit your own settings.(you can even define user variables from Pinegrow settings).
> **IMPORTANT** Don't change the theme name and theme slug yet. This part will be evocated later.
- Save the document, Pinegrow will ask you to export the theme to your theme folder, just proceed.(WordPress menu > Export Theme)


## Configure and test the ST2
It is now time to configure and test the ST2 to fully understand the default behavior.

> Note: This behavior may of course be modified or altered by you in the future.

- From the Dashboard of the local WordPress instance, activate the ST2. (Appearance>Themes>Activate button)
- Click on the Customize button so you can start to play with some cool settings:

    - **ST2 Theme Settings**: Select if you want a sidebar on the right or the left (not both currently)
    - **ST2 Header Settings**: Select if you want to activate the display of the global Jumbotron (+ select the background color/image, Text color ...)
    - **ST2 Footer Settings**: Enter the content of the footer (Entering HTML tags like links is allowed)
    - **Site Identity**: Choose a logo, enter your website name, tagline and site icon.
    - **Colors**: Set a background color for the whole website.
    - **Background image**: Set a background image for the whole website.

    - **Menu**: Create or Select a primary menu for your website.
    - **Widgets**: Populate your sidebars with widgets.
        - **Hero Slider**: Place two or more widgets here and they will slide! (using Bootstrap and other custom HTML markup through the Custom HTML widget is a good solution)
        - **Hero Canvas**: Full size canvas hero area. (using Bootstrap and other custom HTML markup through the Custom HTML widget is a good solution)
        - **Top Full**: Full top widget with dynamic grid. 
        - **Right Sidebar**: Right Sidebar widget area. 
        - **Left Sidebar**: Left Sidebar widget area.
        - **Bottom Full**: Full bottom widget with dynamic grid.    
    - **Homepage Settings**: Choose what’s displayed on the homepage of your site. (leave the default settings for the moment)
    - **WooCommerce**: Misc WooCommerce settings. (Read WooCommerce documentation)
    - **Additional CSS**: You can add your own CSS code here to customize the appearance and layout of your site. Of course, the best solution is to define all the rules from Pinegrow, directly in your theme files.

    > Pro-Tip: Selective display (i.e. precisely select the pages or templates where a widget will appear) is possible via the use of the [Widget logic](https://wordpress.org/plugins/widget-logic/) plugin. This is a very effective way to customize your site.






