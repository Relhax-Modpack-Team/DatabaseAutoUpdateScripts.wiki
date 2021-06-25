# Current Tasks

## Database parsing tasks

### Notes
- By default, the automation runner will load and save the database using the location in `AutomationRunnerSettings` at the start and end of a run.

### `load_database`
#### Description
Loads the database from a string path
#### Task arguments
- `CustomDatabasePath`: The location to the `database.xml` file. The other xml files are assumed to be in that same directory. The location can be relative or absolute.

### `save_database`
#### Description
Saves the database from a string path
#### Task arguments
- `CustomDatabasePath`: The location to save the database xml to. If the file(s) already exist, they will be over-written.

## Database package transfer tasks

### Notes
- The FTP online folder used for the tasks is the one parsed from the database, in the `database.xml` file

### `package_download`
#### Description
Download the zip file of the package to which the sequence is designed for
#### Task arguments
- `FilePath`: The location to save the file to. If the *directory* to the location does not exist, it will be created. If the *file* already exists, it will be over-written

### `package_upload`
#### Description
Upload a new zip file of the package to which the sequence is designed for
#### Task arguments
- `FilePath`: The location to save the file to. If the *directory* to the location does not exist, it will be created. If the *file* already exists, it will be over-written
- `ZipFileName`: The name of the zip file to use for the FTP location. If the file already exists, it will create a unique name for the file by adding to the end of the filename (filename_1.zip, filename_2.zip, etc.)

## Database downloading tasks

### Notes
- The `DownloadBrowserTask` uses the embedded internet explorer browser built into your OS. Depending on your OS version, it could be Microsoft Edge or Internet Explorer
- The `DownloadBrowserTask` takes a while to run. If possible, try first with the `DownloadHtmlTask` and see if what you want to parse is located in there.