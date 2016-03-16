# Setup
 1. Download chimera dev:

  `svn checkout http://svn.cgl.ucsf.edu/svn/chimera/trunk chimera`

  You need it in addition to your standard Chimera installation to have some updated test modules.

 1. Add Chimera Test Suite to locations:
  1. Menu Favorites -> Preferences ... -> Category Tools
  1. Click Add...
  1. Navigate to the chimera SVN directory, e.g. 

    `/Users/kosinski/devel/chimera/test`

  1. Click Open to add it

# Running tests

```
cd /Users/kosinski/devel/XlinkAnalyzer/pytests/
chimera --pypath ~/devel/XlinkAnalyzer --pypath ~/devel/pyxlinks/ run.py pyt_TestNewFormatRvb12.py
```

It will run the test (open Xla window in this case) and open a web page with the test output.

#Must-do tests:
```
pyt_TestPolI.py
pyt_TestTutorialRvb12.py
pyt_TestLoadTwicePolI.py
```
#Other recommended tests:
```
pyt_TestRvb12_xla_format_no_score.py
pyt_TestRvb12_xla_format.py
pyt_TestRvb12.py
pyt_TestOldFormatRvb12.py
pyt_TestvPol.py
pyt_TestPolI_missing_files.py
pyt_TesoadFromStructurePolI.py
pyt_TesoadFromStructureRvb12.py
pyt_TestLoadFromStructure4A8J.py
pyt_TestLoadFromStructure4A8Jcif.py
```
#Useful for manual debugging (just open the projects):
```
pyt_TestLoadPolI.py 
pyt_TestRvb12.py
```


# Print statements when testing
 By default, they show in the output webpage. To print to shell, do:

`print>>__stdout__, "my print stuff"`


# Adding new tests

 * Test files must follow pyt_*.py convention
