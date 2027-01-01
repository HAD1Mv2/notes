- [Delete locked folder](#delete-locked-folder)

### Delete locked folder
To delete a restricted folder (such as one owned by root or write-protected) in Ubuntu, use the sudo rm -rf command in your terminal: 
```bash
sudo rm -rf /path/to/folder
```
Command Breakdown

- `sudo`. Runs the command with administrator (root) privileges.
- `rm`. The remove command.
- `-r`. Deletes the directory and all of its contents recursively.
- `-f`. Forces deletion without prompting for confirmation on write-protected files. 
  
(Warning: This permanently deletes the folder and bypasses the Trash, so double-check the path before hitting Enter.) 