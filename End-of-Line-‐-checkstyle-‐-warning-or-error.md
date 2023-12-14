Configure autocrlf
Next, we set core.autocrlf (autocrlf stands for auto carriage return line feed). Different systems handle line endings and line breaks differently. If you open a file created on another operating system and do not have this config option set, Git will think you made changes to the file based on the way your operating system handles the line endings.
**For Windows users enter:**

git config --global core.autocrlf true

**For Mac or Linux users enter:**

git config --global core.autocrlf input

When you see warning lub error:  Expected line ending for file is LF(\n), but CRLF(\r\n) is detected, You use this code in your terminal:

git config core.autocrlf false

git rm --cached -r .

git reset --hard

This usually happens when the project is created on UNIX based system & then used on a Windows system because both have different line endings.

[stackoverflow](https://stackoverflow.com/questions/49197652/expected-linebreaks-to-be-lf-but-found-crlf)
