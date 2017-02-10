## Less Watcher
1. Navigate to Project Settings > File Watchers
2. Click + > Custom
3. Name: Grunt - Less
4. Show console: Error (up to you)
5. Deselect Immediate File Synchronization
6. File type: Less
7. Scope: Click … button
8. Click + and add a new scope (local) – name it Grunt - Less Watch, click OK
9. Expand this window
10. With your scope selected, browse in the file tree and select directories that Grunt would be watching and click Include Recursively. (`_assets/css/src`)
11. Make sure that none of the files included in the previous step are minified files (.min.css) (this prevents the resulting output file from endlessly re-triggering Grunt execution)
12. Click OK
13. Program: node.exe (likely `C:\Program FIles\nodejs\node.exe`
14. Arguments:  browse to grunt executable path (likely `C:\Users\<username>\AppData\Roaming\npm\node_modules\grunt-cli\bin\grunt`)
15. Add `concurrent:less` to the end of the Arguments (end of previous step)
15. Working Directory: directory that `gruntfile.js` is located (`$ProjectFileDir$/path/to/gruntfile/`)
16. Click OK to create the File Watcher
17. Click OK to exit the Preferences dialog

## js Watcher
1. Navigate to Project Settings > File Watchers
2. Click + > Custom
3. Name: Grunt - js
4. Show console: Error (up to you)
5. Deselect Immediate File Synchronization
6. File type: Javascript
7. Scope: Click … button
8. Click + and add a new scope (local) – name it Grunt - js Watch, click OK
9. Expand this window
10. With your scope selected, browse in the file tree and select directories that Grunt would be watching and click Include Recursively. (`_assets/js/src`)
11. Make sure that none of the files included in the previous step are minified files (.min.js) (this prevents the resulting output file from endlessly re-triggering Grunt execution)
12. Click OK
13. Program: node.exe (likely `C:\Program FIles\nodejs\node.exe`
14. Arguments:  browse to grunt executable path (likely `C:\Users\<username>\AppData\Roaming\npm\node_modules\grunt-cli\bin\grunt`)
15. Add `concurrent:uglify` to the end of the Arguments (end of previous step)
15. Working Directory: directory that `gruntfile.js` is located (`$ProjectFileDir$/path/to/gruntfile/`)
16. Click OK to create the File Watcher
17. Click OK to exit the Preferences dialog