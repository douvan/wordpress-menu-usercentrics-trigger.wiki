Welcome to the wordpress-menu-usercentrics-trigger wiki!

How to trigger Usercentrics Policy Settings Link javascript from a WordPress menu item.

1/ Create a custom CSS class for your menu item:
    a/ In the "CSS Classes" field, add a custom class (e.g., "trigger-js").
    b/ Link = #
	c/ Click "Save Menu" to save your changes.


2/ Enqueue a custom JavaScript file in your child theme:
    a/ Create a new JavaScript file (e.g., "custom-menu-item-script.js") in your child theme folder.
    b/ Add the following code to the file:
	
	
document.addEventListener('DOMContentLoaded', function() {
    var triggerJsMenuItem = document.querySelector('.trigger-js > a');

    if (triggerJsMenuItem) {
        triggerJsMenuItem.addEventListener('click', function(event) {
            event.preventDefault();
            UC_UI.showSecondLayer();
        });
    }
});


3/ Add the custom function to enqueue JavaScript to your WordPress child theme's functions.php file.

<?php 
//<~ enqueue the custom JavaScript file for Usercentrics Policy Settings Link in menu item
function my_custom_menu_item_scripts() {
    wp_enqueue_script('custom-menu-item-script', get_stylesheet_directory_uri() . '/custom-menu-item-script.js', array('jquery'), '1.0', true);
}
add_action('wp_enqueue_scripts', 'my_custom_menu_item_scripts');
?>

