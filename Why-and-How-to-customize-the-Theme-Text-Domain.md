The theme TEXT DOMAIN is a very important part of the successful localization of your theme and Pinegrow handle most of the job when you export your theme.

**IMPORTANT**: the theme TEXT DOMAIN **=** the slug you have chosen for your theme from the WordPress Site settings

![ST2 Slug]( https://st2demo.pinegrow.com/wp-content/uploads/2018/07/theme_slug.jpg)

Because the ST2 also contain extra PHP templates, you will have to **manually tweak a few files** to make your theme fully conform and guidelines compliant.

This is done from your favorite code editor by doing a search on the **'st2'** string (this is the current **slug** of the ST2) then replace it with your own Text Domain.(the **slug** you have chosen for your theme from the WordPress Site settings)

Example: A search on the string 'st2' in product-searchform.php from WooCommerce:

![Search-Replace Text Domain](https://st2demo.pinegrow.com/wp-content/uploads/2018/07/search_replace_text_domain.jpg)



**Concerned files:**
- /woocommerce/ all the templates
- /inc/custom-comments.php
- /inc/custom-header.php
- /inc/editor.php
- comments.php
- searchform.php

**IMPORTANT**: Not all st2 strings are related to the TEXT DOMAIN and **Function names** are **ALSO prefixed** with the **st2** TEXT DOMAIN (for example st2_FunctionName). It's not mandatory (but it's more professional) and it's up to you to customize also the function names.


[Read more](https://codex.wordpress.org/I18n_for_WordPress_Developers) about WordPress internationalization.

