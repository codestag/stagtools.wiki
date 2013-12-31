**StagTools** supports following four custom post types:

- Portfolio
- Slides
- Team
- Testimonials

By default, plugin doesn’t adds the custom post type files on your WordPress. You’ll need to define theme in your theme to activate them. For instance, to use *Portfolio* custom post type, you’ll have to add the following in your theme:

    add_theme_support( 'post-type', array( 'portfolio' ) );

You can pass multiple arguments in array to add support for other post types: ``array( 'portfolio', 'slides' )``.

You can change the slug of **portfolio** and its taxonomy **skill** to something else under *StagTools Settings*.

Portfolio post type supports these post features: title, editor, thumbnail, revisions. To add more, you’ll need to add a filter on ``stag_portfolio_supports`` with an array of features to add. You can also use the filter ``stag_portfolio_post_type_args`` to completely replace the post type arguments and add custom.