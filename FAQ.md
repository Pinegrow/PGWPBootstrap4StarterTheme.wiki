## Is it possible to upgrade a Starter Theme 1.x project to the Starter Theme 2 version?

No. The WordPress Starter Theme 2 is not an update of the previous version (1.2) but a totally new version.

By essence, if you work with our Starter Themes (version 1 or 2), any customized project is a totally unique project by itself and the result is not really the Starter Theme anymore: 
* Default templates can be highly modified
* New templates can be added
* And a lot more tweaks can be done to fit your needs and likings

So proceeding to an upgrade would kill most of your changes.

However, for parts that are not meant to be customized when you design a new theme (like the Bootstrap source files), it is still possible to proceed to a selective fork of some very specific elements - when they are updated on the main project -.

## What is the typical workflow if I decide to use the ST2?

* From Github, grab a copy of the last version of the project
* Start the customization
* Export your theme and check the results
* Iterate
* And that's it.

> Pro-Tip: It is a good idea to use a Git to keep tracks of all your changes

## In Pinegrow, some important parts of the ST2 are not visible (hidden)! Why?

This is mainly for "design" reasons.

Because you design templates for the WordPress CMS, quite often, what's on screen will depend on the user choice but still, you have to take care of all the cases. For example, if you offer the choice to display or not a specific element through the use of the WordPress customizer, you have to take care of both situations. (visible or not).

Because Pinegrow is a visual design tool, to prevent the chaos in your HTML templates, the **Hide in Pinegrow** action is very useful so you can display the most common case and hide the optional choices.

In the following screenshot, the left sidebar is not visible because the status **Hide in Pinegrow** is set.

[![Some parts are not visible in the HTML templates](https://st2demo.pinegrow.com/wp-content/uploads/2018/07/FAQ_parts_not_visible_in_HTML_template.jpg)](https://st2demo.pinegrow.com/wp-content/uploads/2018/07/FAQ_parts_not_visible_in_HTML_template.jpg)


## What is the **theme-settings.html** template?

While Pinegrow WP offers a really convenient way to setup all the WordPress actions directly from your HTML templates, there comes times when a web developer needs a bit of organization in his workflow, not only because such an approach is cleaner, but also for maintenance and evolution purposes. It’s always a good idea to consider solutions that can definitely ease your job.

The **theme-settings.html** page is a **configuration file** that is not part of the theme but that serve to setup all the features that are not related to one specific template but to the whole theme like:

- Customizer sections
- Custom Post types
- And more ....

During the theme export, **these settings end up in the functions.php** file.

> You can decide of any presentation you want, the settings page is not public and will not be viewed in a browser. It is just meant to provide you with a way to set and maintain your global theme settings from Pinegrow.

You can read our [documentation](docsbeta.pinegrow.com/why-and-how-to-create-a-settings-page/) about the Theme Settings page. (note: the documentation is created with Pinegrow 2.x but the process is EXACTLY the same with Pinegrow 4).

## WordPress comes with jQuery, do I still have to enqueue the jQuery file manually from the master page template?

Please see the following screenshot:

![jQuery](https://st2demo.pinegrow.com/wp-content/uploads/2018/07/enqueue_jquery_01.jpg)

* For the "local" view of the HTML files, a local version of jQuery is loaded so you can see the result of your custom scripts **BUT** it is set to **Don't export** so it's not exported.
* For the export - because WordPress already includes a copy of jQuery - we use the smart and intended way so the WordPress jQuery is loaded​​​​​.

## Where did Body Class action go?

Since Pinegrow 4.6, **Body class action** is no longer required. Pinegrow auto-adds **get_body_class** on the body element.

## From the WordPress customizer, all widgets are visible even if I use the Widget Logic plugin to define specific display conditions. Why?

From the WordPress customizer, all widgets are visible but the ones that should be hidden (per custom logic) are semi-transparent. This is done this way to better understand what widgets are in-use.

See Widget Logic [support forum](https://wordpress.org/support/topic/logic-not-working-in-customizer/).

## Can I sell a theme created with the ST2?

The WordPress Starter Theme **2** is distributed under the terms of the [GNU GPL version 2](http://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html) so the answer is a **big YES**, as long as you follow the GNU GPL version 2 [license terms](http://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html).

## Do you offer some kind of support?

The ST2 being a free software, we’re unable to provide extensive support or step by step / custom instructions / guides about HTML and CSS, Bootstrap & and extended custom functionalities related to WordPress.

However, we take good note of all the questions/use case we receive at our [Support Email](https://pinegrow.com/contact-us/) and depending on the frequency of similar requests, we may publish specific tutorials on the [project Wiki](https://github.com/Pinegrow/PGWPBootstrap4StarterTheme/wiki) in the near future.

## The ST2 being an open-source project, can I contribute to the code and provide fixes and/or features?

Absolutely!! See our [Contribution Guidelines](https://github.com/Pinegrow/PGWPBootstrap4StarterTheme/blob/master/CONTRIBUTING.md), [Code of conduct](https://github.com/Pinegrow/PGWPBootstrap4StarterTheme/blob/master/CODE-OF-CONDUCT.md) and [Issue Template](https://github.com/Pinegrow/PGWPBootstrap4StarterTheme/blob/master/ISSUE_TEMPLATE.md).