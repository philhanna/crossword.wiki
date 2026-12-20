## Attaching files to a puzzle

The **Files** tab in the sidebar keeps files with a puzzle, such as notes or a
cover letter. The files are stored in the puzzle database, along with every
changed version.

The puzzle must have been saved under a name first.

### Attaching

Click **Attach file…** and type the file's path (`~` is your home folder). The
file must be inside your home folder, must not be hidden or in a hidden folder,
and can be at most 5 MB. The paths are on the computer running the server.

### Checking in and out

| Status | Meaning |
|---|---|
| **Stored** | The file is only in the database, not on disk |
| **Checked out** | The file is on disk and matches the latest stored version |
| **Checked out, changed** | The file on disk differs from the latest stored version |
| **Cannot read file** | The file is on disk but can't be read |

- **Check in** stores the file and then **deletes it from disk**.
- **Check out** writes the latest version back to disk so you can work on it.

Changed files are stored automatically when you open, save or close the
puzzle. **Sync now** does the same on demand.

### Other actions

- **Versions** lists the stored versions, newest first. **Restore** writes one
  back to the file's path, and **Restore to…** writes it somewhere else. You
  are asked before anything different is overwritten.
- **Change path** points the attachment at another file, keeping its versions.
- **Remove** deletes the attachment and all its versions. A file on disk is
  left alone. If the status is **Stored**, this deletes your only copy.

**Save as…** gives the new puzzle the same attached files. Deleting a puzzle
deletes its attachments and their versions, including checked-in files that
exist nowhere else.
