### Top Level Design
1. Library directory created if not already existing
2. User chooses file they want to add
3. User gives name for new file
4. File is copied to new file with record separator before the row delimiter (given)
5. User previews file and makes any changes
6. New file saved to library location

### Sample Classes Needed
- class to communicate on the command line to user, similar to InputHelper
- class to process the reading file to add new line when needed
- class to create appropriate library directory

### Rough Outline
```
run {
    create Library directory
    Input Helper: What file to do you want to add? -> String fName
    BufferedReader opens fName
    Input Helper: What do you want to name the file? -> String newName
    new File(newName) in location Library
    
    Read through:
        while line is not null {
            BufferedReader line replace "row" with "new line + row"
            BufferedWriter line to new file
        }
    
    close files
    System.out.println("New file " + newName + "has been saved.");
}
```