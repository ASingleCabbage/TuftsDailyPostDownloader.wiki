The PostDownloader interface provides various options for downloading posts
### **Post Count**: sets limits on how many posts to download
* **All posts**: everything that fits the other search criterias
* **Only the first**: download a specified amount of posts; which ones to download are determined by the **Output Ordering** options
### **Date Filter**: filter posts by date
* **Get Posts After**: only get posts after the specified date
* **Get Posts Before**: only get posts before the specified date
Wordpress seems to use the GMT time for date filtering when I checked, but its always better if you double check yourself, as I can't find clear official documentation on this.
### **Tag Filter**: filter posts with tags
The program only recognizes tag IDs at the moment. Type in a tag ID to get posts with the specified tag. Add a minus sign in front of a tag to exclude it from the search. Put a space between tags if you want to search with more than one tag.
For example, `82 -94 23 -21` only get posts that have tags `82` and `23`, and exclude those with tags `94` and `21`.