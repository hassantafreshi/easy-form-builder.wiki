# Easy Form Builder Technical Change Log

## v3.7.14
*  Updated the cache cleanup function (cache_cleaner_Efb) in the class-Emsf-public.php file to resolve an issue related to the LiteSpeed Cache plugin.

( `do_action( 'litespeed_purge_post', $page_id );` )

In the earlier version, users encountered a 403 error when trying to submit a form for the second time. This problem occurred because of a conflict with the LiteSpeed Cache plugin.

## v3.7.14

* Fixed problems concerning the sending of email notifications for forms, specifically those linked to the HTML version of server support.

## v3.7.12
## v3.7.11
* **Updated the row statement on function.php**: `isset($_SERVER['HTTP_USER_AGENT']) ? strtolower($_SERVER['HTTP_USER_AGENT']) : null;`

 Pervious version get syntax error because when bot visit page set null to strtolower and get error.

## v3.7.10
* **Updated enqueue_jquery function**: (class-Emsf-public.php) Upgraded to the latest jQuery version for better performance and security.

* **Added Address Field**: (val.js, new.js, admin.js) Implemented a new field specifically designed for capturing full addresses, improving data accuracy and user experience.

* **Changed Email Template Button Text**: (class-Emsf-public.php, functions.php) Updated the button text to "View message and reply" for clearer user guidance.

* **Moved lan_subdomain_wsteam_efb function**: (admin.js, new.js) Refactored the code by moving this function from admin.js to new.js for better organization and maintainability.

* **Fixed added last column to CSV file**:  (list_form.js) Addressed the functionality to append the last column to the CSV file, ensuring that it is included in the downloaded CSV file.

* **Improved Form Preview in Easy Form Builder Panel**

***Technical Details:***

* Refactored JavaScript Files: 

Moved handle_change_event_efb to new.js for better organization.

Replaced all instances of `sendBack_emsFormBuilder_pub.findIndex(x => x.id_ === id_)` with the new function get_row_sendback_by_id_efb(id)

* Created new.js for common reusable functions. 

Moved sendBack_emsFormBuilder_pub to new.js for improved modularity.

* Enhanced Preview Validation: 

Added handle_change_event_efb to admin/core.js for consistent validation in both the builder and preview.

Implemented offset_view_efb in admin/core.js and public/core.js for code optimization.

* Variables Renaming: 

Replaced ajax_object_efm to efb_var across admin/core.js and new.js for clarity.

* Functions Consolidation: 

Moved sendBack_emsFormBuilder_pub from list_form.js to new.js for unified functionality.

* Functions Updates: 

Improved valid_email_emsFormBuilder in admin/core.js for enhanced email validation.

Enhanced valid_file_emsFormBuilder in admin/core.js and public/core.js for refined file validation.

Added new parameters to valid_file_emsFormBuilder in public/core.js for expanded capabilities.

* Additional Updates: 

Updated create_dadfile_efb and viewfileEfb for specific improvements

Updated all occurrences of sendBack_emsFormBuilder_pub.findIndex(x => ) to ensure that x is not null and that it has the required property."








