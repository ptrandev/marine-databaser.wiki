The "Files" page is where you can search through all the files tracked by the database, view metadata, and manage metadata. Note that Marine Databaser only shows the top 10,000 results at a time.

<img width="1840" alt="Screenshot 2024-04-24 at 10 48 01 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/b465d5c4-56d0-4cb4-b07d-d16dac6d66aa">

# File Search

There are 5 properties that can be filtered through using the program:
1. File Name, Path, Notes: Using the search bar, you can find files by searching for matching file name, path, or notes.
2. Directories: You can narrow your search by only searching certain directories.
3. Tags: You can constrain your search so that files must contain certain tags to show up in the search results.
4. File Types: You can search for specific types of files (video, image, etc).
5. File Parents: Allows you to narrow down by files that are products of certain original files. File parents and children are generated from the Extract Audio and Splice Video features.

Using the "Clear Filters" button will reset the Directories, Tags, File Types, and File Parents filters.

# File Table

The File Table shows the search results from a file search.

<img width="1840" alt="Screenshot 2024-04-24 at 11 07 26 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/83b75d8a-b5ef-4139-9981-2a803b2b2a28">

Each row represents a file. The checkbox allows you to select the file for bulk operations. The icon shows you what type of file it is. Hovering over the icon will reveal a tooltip giving you greater information about the file type. For example, `audio/mp3` for an MP3 file. The row also contains the name of the file and its file path. The icons to the right allow you to perform specific actions on the file.

<img width="1840" alt="Screenshot 2024-04-24 at 11 07 52 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/5460b4dd-f77e-4789-b6c6-de0be2cb50e1">

## Adding File Notes

File notes are used as a personal notebook. This allows you to write down in-depth, important information about a file and use the search bar to find it later.

## Add/Delete File Tags

File tags are used to quickly identify what a file contains. Think of this like the genre, year, etc. tags present in a database library.

You can add a file tag using the "Tag" icon next to each folder. This reveals the "Tag" interface. Here, you'll be able to add and remove tags. Once you're done, exit the interface and the tags will be added to the file.

<img width="1840" alt="Screenshot 2024-04-24 at 11 01 18 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/b878db23-7c2b-4e94-a799-f78e1bd5beec">

<img width="1840" alt="Screenshot 2024-04-24 at 11 02 09 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/196a4f08-0451-4e7f-b9fa-6ce93c9df646">

<img width="1840" alt="Screenshot 2024-04-24 at 11 02 38 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/876ab248-adab-48b3-8bf3-cd13c43fac37">

<img width="1840" alt="Screenshot 2024-04-24 at 11 03 40 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/d62d0102-3fdb-4200-a994-c1806cc3d0f6">

If you want to modify the tags of multiple files at once, you can select the files you want to modify using the checkboxes and then click the "Tag" icon at the top of the table.

<img width="1840" alt="Screenshot 2024-04-24 at 11 04 01 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/aebce82b-f9f6-4b53-977e-9399580c4812">

## Splice Video Button

If the program has identified the file as a video, you will have the option of sending the video to the "Splice Video" page to be spliced. If there is already a splice video project, it will ask you before overriding it. This button is greyed out for files that the program has identified as not a video.

## Kebab Menu

The kebab menu is the three vertical dots icon next to each file. This exposes a few extra functions for your convenience.

<img width="1840" alt="Screenshot 2024-04-24 at 10 58 16 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/2a2eabf5-953f-486a-963f-618460635489">

<img width="1840" alt="Screenshot 2024-04-24 at 10 59 03 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/7fb35757-5fe0-46de-b977-3ffe72741ebc">

### Rename File

This feature allows you to quickly and easily rename a file in Marine Databaser and have the change automatically synced up in the database.

### Open File Folder

This allows you to open the folder in which the file is located.

### Open File

This opens the file in the default program for the file. For example, if the file is an audio file, it will open the file in your comptuer's default media player. If the file is a PDF file, it will open it up in your computer's default document viewer.