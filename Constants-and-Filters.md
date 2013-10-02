## Constants
##### STAG_PORTFOLIO_DISABLE_ARCHIVE
Defining this constant to true would disable the archives for portfolio post type. For example you can try putting following in your theme's functions.php:

    define( 'STAG_PORTFOLIO_DISABLE_ARCHIVE', true );

##### STAG_PORTFOLIO_SLUG
This constant allows you to change the post type slug of the portfolio post type. By default the slug is portfolio, resulting in URLs that looks like this: http://yoursite.com/portfolio/portfolio-title, but by using this constant, you can define the slug as anything you want.

Place the following in your functions.php or any custom plugin to change the slug of the portfolio post type:

    define( 'STAG_PORTFOLIO_SLUG', 'my-portfolio-slug' );

**Note:** You will want to resave your permalink structure after doing this.

##### STAG_PORTFOLIO_DISABLE_REWRITE
This constant allows you to disable the “pretty URLs” for the portfolio post type. Some sites, particularly those not using the portfolio post type archive, may want to remove the rewrite structure of the custom post type entirely. This constant allows you to do that.

To disable the rewrite, place this in your functions.php or any custom plugin:

    define('STAG_DISABLE_REWRITE', true);

**Note:** You will want to resave your permalink structure after doing this.

## Filters
##### stag_portfolio_labels
The ``stag_portfolio_labels`` filter is used to modify Portfolio post type labels.

##### stag_portfolio_supports
You can use this filter to add more supported fields to post type portfolio. Defaults are ``title``, ``editor`` and ``thumbnail``.

##### stag_portfolio_post_type_args
The ``stag_portfolio_post_type_args`` filter is useful when you want to completely replace the Portfolio post type arguments with your own.

***
_All of these constants and filters can be located under ``cpt/cpt-portfolio.php``_