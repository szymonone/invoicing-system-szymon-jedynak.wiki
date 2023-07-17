When you see Expected line ending for file is LF(\n), but CRLF(\r\n) is detected, You need use in your terminal: 

git config core.autocrlf false

git rm --cached -r .

git reset --hard

Expected line ending for file is LF(\n), but CRLF(\r\n) is detected.