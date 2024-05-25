### Description

The control_projects_get_title function retrieves the title for the current post or archive page. It includes custom handling for archive pages, allowing for different titles to be set based on the post type

### Parameters

This function does not accept any parameters.

### Return

    string: The title of the current post or archive page.

### Usage

```php
$title = control_projects_get_title();
echo $title;
```

### Function Code

```php
if (!function_exists('control_projects_get_title')) {
    /**
     * Retrieves the title for the current post or archive page, with custom handling for archive pages.
     *
     * @return string The title of the current post or archive page.
     */
    function control_projects_get_title() {
        $title = get_the_title();

        if (is_post_type_archive()) {
            $title = get_the_archive_title();
            global $control_projects_archive_pages;
            $post_type = get_post_type();

            if (!empty($control_projects_archive_pages[$post_type])) {
                $title = get_the_title($control_projects_archive_pages[$post_type]);
            }
        }

        return $title;
    }
}
```

### Notes

* This function first attempts to retrieve the title of the current post using get_the_title().
* If the current page is an archive page (determined by is_post_type_archive()), it retrieves the archive title using get_the_archive_title().
* It then checks if a custom title is set for the archive page of the current post type by checking the global $control_projects_archive_pages array.
* If a custom title is set, it overrides the archive title with this custom title.

This function is useful for customizing titles on different types of pages within a WordPress site, particularly for custom post type archives.
