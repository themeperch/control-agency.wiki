### Add theme support
Must be called in the theme’s functions.php file to work.
If attached to a hook, it must be [‘after_setup_theme’](https://developer.wordpress.org/reference/hooks/after_setup_theme/).
The [‘init’](https://developer.wordpress.org/reference/hooks/init/) hook may be too late for some features.

`add_theme_support( 'control-projects' );`

### Files and folders
Take note of the files/folders marked required because they are necessary for **Control Projects** plugin to work:
`wp-content/themes/THEMENAME/control-agency/`

    admin/
        settings/
        blocks/
    blocks/
    components/
    global/  
    project/
        loop/
        single/
        template-files.php
    service/
        loop/
        single/
        template-files.php
    member/
        loop/
        single/
        template-files.php
    job/
        loop/
        single/
        template-files.php
    config.php