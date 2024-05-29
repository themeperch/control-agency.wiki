## Settings Page 
By using these hooks and filters, developers can extend and customize the Control Agency settings page to meet their specific needs.

### Tabs Configuration

The `$tabs` array defines the tabs for the settings page. Each key in the array represents a tab, with associated label and icon.

#### Default Tabs Structure

```php
$tabs = array(
    'general' => array(
        'label' => 'General',
        'icon'  => 'dashicons-admin-generic'
    )
);
apply_filters("control_agency_settings_tabs", $tabs);
```

**Tabs Array Keys Description**

    **general**: Key for the General tab.
        **label**: The label displayed on the tab, here it is 'General'.
        **icon**: The icon displayed on the tab, here it is 'dashicons-admin-generic'.

**Example Usage**

When implementing this in your code, you can add more tabs or modify existing ones by applying the filter.

```php
function custom_control_agency_settings_tabs($tabs) {
    $tabs['advanced'] = array(
        'label' => 'Advanced',
        'icon'  => 'dashicons-admin-tools'
    );
    return $tabs;
}
add_filter('control_agency_settings_tabs', 'custom_control_agency_settings_tabs');
```

In this example, a new tab called 'Advanced' with the icon 'dashicons-admin-tools' is added to the settings page.

**Modifying an Existing Tab**
```php
function modify_control_agency_settings_tabs($tabs) {
    if (isset($tabs['general'])) {
        $tabs['general']['label'] = 'Basic Settings';
    }
    return $tabs;
}
add_filter('control_agency_settings_tabs', 'modify_control_agency_settings_tabs');
```



