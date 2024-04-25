## Basics

### Step 1: Set-up
<p>

1. Download HSort
2. Open the HSort folder
3. Inside the folder: [Shift] + [Right Click] -> Select "Open PowerShell window here"
4. Type in .\HSort and hit enter.
5. A Settings.txt file will open. Edit it to your liking.
6. Save and close it.

</p>

### Step 2: Run
<p>

1. Open PowerShell again as above (if you have closed it).
2. Type in .\HSort again and hit enter.
3. Follow the instructions.

</p>

### Step 3: In Kavita (optional)

<p> 
1. Open your Library-folder
2. This contains antoher folder of the same name. This is the folder to select in Kavita.
</p>

<p>
It takes Kavita usually three scans to display all Items and Covers correctly.
So after the initial scan, do another <strong> two forced scans </strong> from here:
</p>

#### Doing a forced scan

![ForcedScan1](https://github.com/marsanthe/HSort/blob/main/Images/ForcedScan%201.jpg)



![ForcedScan2](https://github.com/marsanthe/HSort/blob/main/Images/ForcedScan%202.jpg)



![ForcedScan3](https://github.com/marsanthe/HSort/blob/main/Images/ForcedScan%203.jpg)


## Modes of Operation

<p> 
How the script operates depends on the several factors:

1. Was the script run before?
2. If yes, what is/are the name/s of the libraries created?
3. What has changed in Settings.txt after the last scan?  
</p>

<strong> All entries are to be made in Settings.txt located at</strong>
    
    Drive:\Users\YourUserName\AppData\Roaming\HSort\Settings.txt

### Creating a New Library

<p> 
HSort stores the names of the libraries you created.
When you want to create a new library, enter a library name that is not associated with an existing library.
</p>

### Updating an Existing Library

<p> 
<strong> If you just want to update the library you created last from the same source, you can simply run HSort again. There's no need to do anything with Settings.txt.<br> HSort remembers all your settings.</strong>
</p>
<p> 
Enter the library name of an existing library and the corresponding target directory (The parent directory of the library you want to update).
You can either update a library from the same source it was created from, in case you added new files to this source.
Or you can enter the path to a new source to update the library from.
</p>

### Moving a Library
<p> 
If you want to move a library, HSort has to be made aware of that.
To do so, enter the name of the library you want to move (or you already moved), and the location 
you want to move the library to (Target).
HSort will then ask you if you want to move the library.
Confirm. HSort can then be used as before.
</p>