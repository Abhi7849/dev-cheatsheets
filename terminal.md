# Terminal Cheat Sheet

[← Back to index](README.md)

Linux/macOS shell basics. On Windows, these work in Git Bash, WSL, and partly in PowerShell.

## Where am I?
```bash
pwd                  # current folder
ls                   # list files
ls -la               # list all, with details
cd folder            # go into folder
cd ..                # go up one level
cd ~                 # go home
```

## Files and folders
```bash
mkdir project        # create folder
touch notes.txt      # create empty file
cp a.txt b.txt       # copy file
cp -r folder1 folder2  # copy folder
mv old.txt new.txt   # rename / move
rm file.txt          # delete file (no recycle bin!)
rm -r folder         # delete folder and contents — careful
cat notes.txt        # print file
less notes.txt       # scroll file (q to quit)
head -n 20 notes.txt # first 20 lines
tail -n 20 notes.txt # last 20 lines
```

## Search
```bash
grep "hello" notes.txt        # find text in file
grep -r "TODO" .              # search all files here
find . -name "*.py"           # find files by name
which python3                 # where is a command?
history                       # past commands
```

## Pipes and redirection
```bash
ls > list.txt         # save output to file (overwrite)
ls >> list.txt        # append to file
cat notes.txt | grep hello   # pipe output into next command
wc -l notes.txt       # count lines
```

## Permissions
```bash
chmod +x script.sh    # make executable
./script.sh           # run it
ls -l                 # see permissions
```

## Processes
```bash
ps aux                # running processes
top                   # live process view (q to quit)
Ctrl+C                # stop running command
Ctrl+Z                # pause, then `fg` to resume
```

## Handy
```bash
clear                 # clean screen (or Ctrl+L)
echo "hello"          # print text
date                  # current date/time
whoami                # current user
Tab                   # autocomplete file/command names
Up arrow              # previous command
```
