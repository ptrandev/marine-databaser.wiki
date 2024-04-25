The directories page allows you to manage the directories tracked by the database. "Directories" is just a fancy word for "folder." The program will track all of the files in the directory.

You can sync the program up with file changes using the "refresh directory" buttons.

# Adding a New Directory

Clicking the "New Directory" button allows you to track a new directory in the database.

<img width="1840" alt="Screenshot 2024-04-24 at 10 14 13 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/50457599-dd77-4b4f-bd93-ffa91bf83bcc">

<img width="1840" alt="Screenshot 2024-04-24 at 10 14 29 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/f76b7f2a-5227-4457-9d44-9f17ec47f567">

After a brief "initialization" period, the new directory will now show up in the interface.

<img width="1840" alt="Screenshot 2024-04-24 at 10 14 33 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/fc8c511e-f68e-4a07-ba66-a634c9506622">

# Search Directory

You can use the search bar in order to find a directory by directory name or path.

<img width="1840" alt="Screenshot 2024-04-24 at 10 16 22 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/b20bc8b0-22f1-4e1e-bbe7-fbe636610a22">

<img width="1840" alt="Screenshot 2024-04-24 at 10 16 29 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/b9c20feb-f995-493c-b00c-04677ddfd2fb">

# Refreshing Directories

## Refresh All Directories

Clicking the "Refresh All Directories" button allows you to refresh all directories at once. This updates the files tracked by the database in the following manner:
1. Files deleted from a directory will also be removed from the database.
2. Files that have been renamed, modified, or moved within a directory will be refreshed in the database.

You are given a confirmation dialog to ensure that this is the action you want to take.

<img width="1840" alt="Screenshot 2024-04-24 at 10 17 10 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/50551dfb-0bb6-4947-be75-8a4707547c27">

<img width="1840" alt="Screenshot 2024-04-24 at 10 17 21 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/9c035336-342e-41e8-b9ca-6dce38e5f553">

Refreshing all directories may take some time. After it has concluded, you are given a summary of updates for each directory.

<img width="1840" alt="Screenshot 2024-04-24 at 10 20 06 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/d9426915-6487-4b91-803b-27766b132457">

If a directory can't be found, the program will inform you that it has been skipped. If the directory is stored on an external device, ensure that the external device is plugged in. If the directory has been deleted, use the "Delete Directory" feature to remove it from Marine Databaser. If the directory has moved, use the "Set Directory Location" feature to tell the program to look in a new location for the directory.

<img width="1840" alt="Screenshot 2024-04-24 at 10 24 35 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/a04776a3-4efd-4b54-86de-b1590b60959b">

## Refresh Single Directory

You are also able to refresh a single directory using the refresh button next to each directory. This is preferable when you only want to sync up a single directory instead of all directories tracked by the program.

<img width="1840" alt="Screenshot 2024-04-24 at 10 20 32 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/ac8eeeec-b961-48b3-8dae-19fa14292acc">

# Deleting Directories

To delete a directory, click the delete icon next to the directory you want to delete. This will permanently remove all data tracked about the files in that directory. It is recommended that you export the database before performing a destructive action like this, since you may want to restore from a previous known good state if this action was made in error.

<img width="1840" alt="Screenshot 2024-04-24 at 10 39 38 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/ea2c971d-460b-41be-a064-7ec082c1b242">

After clicking the "delete" icon, you will be presented with a confirmation dialog to ensure that you intend to perform this action. After clicking "Delete Directory," the directory and all the data of its associated files will be removed from the database.

<img width="1840" alt="Screenshot 2024-04-24 at 10 40 07 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/ab3487d2-3f95-41f4-8fa2-7f92de34e996">

# Open Directory

## Accessible Directory

Click on the Folder icon next to the directory you want to visit. This will open the directory in your computer's default file browser.

<img width="1840" alt="Screenshot 2024-04-24 at 10 38 24 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/d82ff40a-f23b-4736-96f6-d0283e929504">

<img width="1728" alt="Screenshot 2024-04-24 at 10 39 11 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/7a9289a3-1a89-4737-adf1-6e76ad797230">

## Inaccessible Directory

If the directory has a warning icon next to it, this means that the directory is inaccessible for some reason. Clicking the warning icon will check to see if the directory is accessible. 

<img width="1840" alt="Screenshot 2024-04-24 at 10 32 16 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/514e0fdd-8f45-49c3-a4e2-7f3a3e44f73c">

This may occur if the directory has...
1) moved. Use the "Set Directory Location" feature to set the new directory location.
2) been deleted. Use the "Delete Directory" feature to remove the directory.
3) is on an unconnected external drive. To resolve this, reconnect the external drive.

Then, click on the warning icon to check if the directory is accessible. If it is accessible, it will turn into a folder icon.

# Set Directory Location

If you have moved the directory to a new location, you will need to use the "Set Directory Location" feature in order to tell the program where to look for the directory. You can do this by clicking on the "folder with arrow icon" next to the target directory.

<img width="1840" alt="Screenshot 2024-04-24 at 10 36 19 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/32ac34c0-adab-4264-8379-
24d2078d527f">

You will be greeted with a confirmation dialog explaining what this does. After clicking "Set New Directory Location" you will be able to set the new location of the directory.

<img width="1840" alt="Screenshot 2024-04-24 at 10 36 44 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/28f6edb0-f2ee-42e8-b5b4-8e2a61da642c">

<img width="1840" alt="Screenshot 2024-04-24 at 10 37 34 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/e9bdc4a4-3184-40c6-9ad2-aaa2107b88dd">

<img width="1840" alt="Screenshot 2024-04-24 at 10 37 41 PM" src="https://github.com/ptrandev/marine-databaser/assets/15660380/b7ff354f-f478-4f2b-ae38-27764ce2d7d6">
