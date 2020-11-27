# Rewrite of the plugin

I have in mind to rewrite the factory, make it simpler, and introduce an automatic mapping function:

1. the first `text` field -> maps to the `title` of a post.
2. the first `textarea` maps to the content, else the next `text` field.
3. subsequent fields all get mapped to meta fields.
4. empty `dropdown`/`checkbox`/`radio` fields are left unmapped (user can map it to taxonomies).
5. each mapped field can be changed with a dropdown (as is the case currently).
6. 

6. mapping format to match ACF plugin 