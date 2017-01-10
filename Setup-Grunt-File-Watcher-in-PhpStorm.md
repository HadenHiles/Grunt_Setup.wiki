1. Navigate to Project Settings > File Watchers.
2. Click + > Custom.
3. Name: Grunt.
4. Show console: Always.
5. Deselect Immediate File Synchronization.
6. File type: Any.
7. Scope: Click … button.
8. Click + and add a new scope (local) – name it Grunt Watch, click OK.
9. Expand this window.
10. With your scope selected, browse in the file tree and select directories that Grunt would be watching and click Include Recursively. (assets/css/src, assets/js/src)
11.Select files that Grunt is outputting (such as minified CSS and JS files) that you included in the previous step and click Exclude (this prevents the resulting output file from endlessly re-triggering Grunt execution).
12. Click OK.
13. Program: node.exe (likely C:\Program FIles\nodejs\node.exe
14. Arguments:  browse to grunt executable path (likely C:\Users\<username>\AppData\Roaming\npm\node_modules\grunt-cli\bin\grunt
15. Working Directory: directory that gruntfile.js is located (ex: $ProjectFileDir$\wp-content\themes\themename)
16. Click OK to create the File Watcher.
17. Click OK to exit the Preferences dialog.