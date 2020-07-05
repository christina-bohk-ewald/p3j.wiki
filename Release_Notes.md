# Release Notes

(note that previous issues have not been migrated from the previous [bitbucket repository](https://bitbucket.org/Christina_Bohk/p3j/issues?status=new&status=open))

## Version 0.9.7

* Parameter assignment sets are only migrated if non-empty (`bitbucket issue 1`)

* Progress of potentially time-consuming tasks like report generation, data aggregation, projection saving, and projection importing is now displayed to the user, some of the tasks can also be canceled (`bitbucket issue 8`)

* Database configuration can now be completely handled via `File > Preferences ...` (`bitbucket issue 9`)

* Parameter assignments of non-default sets are not duplicated on import anymore (`bitbucket issue 11`)

* Fixed bug in storing the deviation of parameter assignments (has been re-set to zero upon saving before)

* Fixed bug in handling of some first generation emigrant/immigrant parameters that may lead to wrong results

* Result removal now requires less memory, progress is shown, removal can be cancelled

* Various minor GUI fixes

## Version 0.9.6

* Projections can now be stored and loaded (`bitbucket issue 4`)

* Moved on to Java 7

* Fixed execution when using default storage settings (`bitbucket issue 6`)

* Fixed UI updates during projection removal (`bitbucket issue 5`)

## Version 0.9.5

* Initial release