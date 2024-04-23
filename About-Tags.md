## Using Tags

<p>
A ComicInfo-files can include a list for user-defined tags.<br>
Kavita displays these tags.
This allows us to filter our library by these tags.
</p>

![TagsExample](https://github.com/marsanthe/HSort/blob/main/Images/TagsExample.jpg)

## Creating a Tag-List
<p>
HSort has a short list of inbuild tags (Manga, Doujinshi, Anthology, Date, Decensored...)<br>
If you want HSort to parse the title of your Manga for custom tags, you'll need to edit
Tags.txt in your library-folder.<br>
</p>

<p>
The Tags.txt file consists of Tag-Groups like [Sister] and corresponding Tags, like "Onee". <br> Each Tag-Group can have any number of corresponding tags.
</p>

### Note
0. Do not delete the [Meta]-Group from Tags.txt!
1. Tags are always lowercase.
2. Tag-Groups are allowed to overlap.
3. Tags.txt has to end with any number of "%%%%"

### Example

<p>
Adding the following to Tags.txt<br>

[Sister]<br>
sister<br>
sister's<br>
sister-<br>
-sister<br>
sisters<br>
onee<br>
onee-chan<br>
imouto<br>
sibling<br>
siblings<br>
brother<br>
onii<br>
onii-chan<br>

-will tag any Manga that contains at least one of the tags of the Tag-Group [Sister] with the tag "Sister".<br>
</p>

<p>
Currently HSort only supports single-word tags, so the adding "big sister" will not result in a match,<br> even
if the title contains the phrase "big sister".
</p>