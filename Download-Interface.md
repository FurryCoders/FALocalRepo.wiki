When using the `download` commands, the program divides the terminal into three columns to display information
dynamically about the download in progress.

To the left ae the current user and folder that is being downloaded/updated, the folder page and the entry number on
that page, followed by the entry ID (for journals and submissions).

The center contains the title of the entry being processed.

To the right is a dynamic sidebar that shows the current operation and, once it's completed, its result.

## Sidebar

| Message                                               | Meaning                                                                    |
|-------------------------------------------------------|----------------------------------------------------------------------------|
| <pre>[&nbsp;DOWNLOAD&nbsp;]</pre>                     | Entry/page is being downloaded for parsing                                 |
| <pre>[SEARCHING&nbsp;]</pre>                          | Entry is being searched in the database                                    |
| <pre>[&nbsp;&nbsp;IN&nbsp;DB&nbsp;&nbsp;&nbsp;]</pre> | Entry is already in the archive and was not modified                       |
| <pre>[NOT&nbsp;IN&nbsp;DB&nbsp;]</pre>                | Entry is not in the archive                                                |
| <pre>[&nbsp;UPDATED&nbsp;&nbsp;]</pre>                | Entry is already in the archive and was updated                            |
| <pre>[ADDED&nbsp;FAV&nbsp;]</pre>                     | Entry is already in the archive and a favorite was added                   |
| <pre>[&nbsp;&nbsp;ADDED&nbsp;&nbsp;&nbsp;]</pre>      | Entry was not in the archive and has been added                            |
| <pre>[#######][#]</pre>                               | Submission, file (left bar), and thumbnail (right bar) were added          |
| <pre>[&nbsp;ERROR&nbsp;][#]</pre>                     | Submission was added, but the file encountered an error                    |
| <pre>[#######][E]</pre>                               | Submission was added, but the thumbnail encountered an error               |
| <pre>[&nbsp;ERROR&nbsp;][E]</pre>                     | Submission was added, but both the file and thumbnail encountered an error |
| <pre>[&nbsp;SKIPPED&nbsp;&nbsp;]</pre>                | Entry was not in the database but download was skipped (dry run mode)      |
| <pre>[NOT&nbsp;FOUND&nbsp;]</pre>                     | Entry/user was not found                                                   |
| <pre>[NOT&nbsp;ACTIVE]</pre>                          | User to whom the entry belong has deactivated their account                |
| <pre>[SERVER&nbsp;ERR]</pre>                          | Server encountered an error                                                |
