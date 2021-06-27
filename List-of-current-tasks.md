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

### `download_static`
#### Description
Download a file from a static URL
#### Task arguments
- `Url`: The url to download from
- `DestinationPath`: The destination of where to download the file to. Path can be relative or absolute. If the path to the file doesn't exist, then it will be created

### `download_html`
#### Description
Download the raw (non-script parsed) html page of the website, and get a download url from an HtmlPath search. Then downloads that file.
#### Task arguments
- See `download_static` for previous args.
- `HtmlPath`: The xpath-like search command for the html document. Note these can be tested/created in the HtmlPath tool.

### `download_browser`
#### Description
Use a web browser to navigate to a web page, allow all scripts to run to modify and parse html, then get a download url from an HtmlPath search. Then download that file.
#### Task arguments
- See `download_html` for previous args.
- `WaitTimeMs`: This serves a dual purpose. First purose is to serve as a polling time to check if the document is loaded. The second purpose is to serve as a wait for after the document is loaded. This is because additional scripts may be loading after the page is initially loaded.
- `WaitCounts`: Combined with `WaitTimeMs` to create a total wait time after document is initially loaded. total time ms = `WaitTimeMs` * `WaitCounts`



## Zip file tasks

Soon (tm)



## File tasks

### `file_compare`
#### Description
Calculate the MD5 hash values of two files to compare them. If they are equal, it will cause the sequence to exit early, but not report an error. Otherwise, it will continue.
#### Task arguments
- `FileA`: The path to the first file. Can be relative or absolute.
- `FileB`: The path to the second file. Can be relative of absolute.



## Other tasks

### `shell_exec`
#### Description
Execute a command like you are in the cmd prompt. When the task returns, it will require an exit code of 0 to proceed.
#### Task arguments
- `Wd`: The word directory you want to run the command from.
- `Cmd`: The command to execute.