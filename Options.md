The PostDownloader interface provides various options for downloading posts. For details on how Wordpress handles things on their end, see the [WP REST API Handbook](https://developer.wordpress.org/rest-api/reference/posts/#arguments).
### **Post Count**: sets limits on how many posts to download
* **All posts**: everything that fits the other search criteria
* **Only the first**: download a specified amount of posts; which ones to download are determined by the **Output Ordering** options
### **Date Filter**: filter posts by date
* **Get Posts After**: only get posts after the specified date
* **Get Posts Before**: only get posts before the specified date
Wordpress seems to use GMT-time for date filtering when I checked, but its always better if you double check yourself, as I can't find clear official documentation on this.
### **Tag Filter**: filter posts with tags
The program only recognizes tag IDs at the moment. Type in a tag ID to get posts with the specified tag. Add a minus sign in front of a tag to exclude it from the search. Put a space between tags if you want to search with more than one tag.
For example, `82 -94 23 -21` only get posts that have tags `82` and `23`, and exclude those with tags `94` and `21`.
### **Category Filter**: filter posts with categories
Just like the **Tag Filter** but for categories instead.
### **Search Term**: filter posts matching the given string
I don't know the specifics on how Wordpress searches the articles, as they only say it "limits results to those matching a string".
### **File Save Location**: saves the output to a specified file
Pressing **Change** launches a save file dialog, where you can choose where to save the file.
If you don't have a save location when you download, the program prompts you with a save file dialog.
**Warning** the program won't warn you if you are overwriting an existing file.
### **Output Ordering**: specifies how the posts are ordered 
* **Order By**: order by relevance is not available if you don't search for a term. Others are pretty self-explanatory to the point that I'm not sure what to add
* **Order In**: also pretty self-explanatory
 ### Additional Options
* **Enable Post Processing**: Removes unnecessary keys, empty posts, and converts the article from HTML to plain text. See [**Post Processing**](https://github.com/ASingleCabbage/TuftsDailyPostDownloader/wiki/Post-Processing) page for more details.
* **Downloading Additional Files**: download all category and tag names and IDs. See [**Getting Category and Tag IDs**](https://github.com/ASingleCabbage/TuftsDailyPostDownloader/wiki/Getting-Category-Tag-Name-&-ID) for more details.