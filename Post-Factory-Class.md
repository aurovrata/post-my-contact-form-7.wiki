The post factory class `Cf7_2_Post_Factory` (file: includes/class-cf7-2-post-factory.php) is used both in the front-end and back-end processes to control the posts to which the forms are mapped to.

The factory class differentiates between system posts and custom posts.

# System posts

these are existing posts created by the WordPress core or other plugins/themes.  These are not managed by the factory and therefore does not allow any post configurations to be done by the user.  However, new meta fields can be added to these posts.

# Custom posts

these are posts that created and managed by the factory.  Users can map a form to a new post, configure the label/name and other post attributes (that control the way the post is viewed/queried/access rights and so on), create meta fields as well as taxonomies.

## Post registration

Handled by function **`create_cf7_post_type()`**

Once a post is created its registration properties are stored as meta fields in the `wpcf7_contact_form` post form it is mapped to as meta-fields.

### Registering all posts created by the plugin on `init`

All posts created by the factory need to be registered for each WordPress request as these are now an integral part of the setup.

The function `Cf7_2_Post_Factory::register_cf7_post_maps` is hooked on `init`.

It fetches all the created posts by calling `Cf7_2_Post_Factory::get_mapped_post_types` which returns a list of post IDs corresponding to `wpcf7_contact_form post` that are mapped to posts that have been created by the factory.