With post processing enabled, the program removes less relevant keys from each post entry, removes empty posts, and converts article content from HTML to plain text.

### Post processing steps
1. Removes less relevant keys: Refer to the [API Handbook for details on the deleted keys](https://developer.wordpress.org/rest-api/reference/posts/#schema)
* deletes **_links**
* deletes **comment_status**
* deletes **meta**
* deletes **status**
* deletes **sticky**
* deletes **template**
* deletes **type**
* deletes **ping_status**
* deletes **format**
2. Converts rendered text to plain text:
* converts rendered content and replaces it with **content_text**
* converts rendered excerpt and replaces it with **excerpt_text**
* converts rendered title and replaces it with **title_text**
3. Removes posts that have no content, i.e. only has an image (which is surprisingly common)

If for some reason you'd like the output raw, you can disable post processing by unchecking the **Enable Post Processing** option.