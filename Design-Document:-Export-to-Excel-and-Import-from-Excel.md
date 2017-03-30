## Summary
We'd like to be able to export and import Excel files in addition to already existing CSV export/import. This document describes user interface and technical aspects of the implementation. 

For brevity text below speaks only about export, assuming that the same applies to import.

## User interface
Currently user can choose CSV export option in the list of all export options. We'd like CSV and Excel exports to be a single option called "Export to Spreadsheet" with the ability to choose file type. Export to image already implemented this way: it is a single option with a dropdown for choosing PNG or JPEG file type.



## Technical details

Relevant classes in GanttProject codebase:



## Source code location

This feature should eventually be merged into `master` and published in one of the future versions. The base integration branch for pull requests is `tkt_1216_master`. Please target on using Java 8.