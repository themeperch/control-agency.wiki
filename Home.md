# Welcome to the **Control Projects** plugin wiki!

Take Control of Your **Projects**, **Portfolio**, **Services **& **Team members** – no programming knowledge required. This emphasizes the ability to showcase a creative agency's work. Highlighting the four essential post types in one powerful plugin with easy-to-use UI.

## Theme Integration

### Add theme support
Must be called in the theme’s functions.php file to work.
If attached to a hook, it must be [‘after_setup_theme’](https://developer.wordpress.org/reference/hooks/after_setup_theme/).
The [‘init’](https://developer.wordpress.org/reference/hooks/init/) hook may be too late for some features.

`add_theme_support( 'control-projects' );`

### Files and folders
Take note of the files/folders marked required because they are necessary for **Control Projects** plugin to work:
`wp-content/themes/THEMENAME/control-projects/`

    admin/
        settings/
        blocks/
    blocks/
    components/
    global/
    loop/
    single/
    projects/
        loop/
        single/
        template-files.php
    config.php

## [Function references](https://github.com/themeperch/control-projects/wiki/Function-references)










