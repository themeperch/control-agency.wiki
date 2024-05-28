## control_agency_block_{$id}_args

The following array structure defines the different components of a Control Agency block. Each key in the array corresponds to a specific section or feature within the block.

### Array Structure

```php
$blocks = array(
    'area-of-expertise' => 'area_of_expertise',
    'banner-single' => 'banner_single',
    'faqs' => 'faqs',
    'how-can-grow' => 'how_can_grow',
    'our-team' => 'our_team',
    'post-content' => 'editor_content',
    'project-gallery' => 'project_gallery',
    'project-overview' => 'project_overview',
    'project-parallax' => 'project_parallax',
    'projects-template' => 'projects_template',
    'tags' => 'tags',
    'testimonials' => 'testimonials',
    'what-we-offers' => 'what_we_offers'
);

$blocks = apply_filters("control_agency_block_sections", $blocks);
```  

### Filter Hook  

The filter hook allows for the modification of the arguments array by applying custom filters. The hook syntax includes a dynamic part ({$id}), where the array value is $id

```php
apply_filters("control_agency_block_{$id}_args", $args);
``` 

### Example for project_gallery  

Below is an example of the default arguments ($args) for the project_gallery section:

```php
add_filters("control_agency_block_project_gallery_args", function($args){
    // Modified $args here...
    return $args;
});
```

### More Hooks for Blocks
```php
apply_filters("control_agency_block_{$id}_fields", $fields);  
apply_filters("control_agency_block_{$id}_fields_std", $defaults);  
``` 