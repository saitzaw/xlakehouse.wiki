### BASIC command 
- ls #[ list the file and folder] 

`ls -l # for list file and folder name [permission, number of hard link, owner, group ] `

`ls -ls # list with size `

`ls -lt # with time `

`ls -a #list all with hidden file and folder `
`
- cp #[Copy the file and folder] 
`cp $HOME/file path/`

`cp -r $HOME/folder path`

`cp src/path/folder des/path`

- mv [move the file, similar to cut] 
- touch [make a new file]
- mkdir [make a directory]
- rm  [remove a folder or file]
- echo 

### permission 
- r # read permission 
- w # write permission
- x # execution permission

### admin command 
- chmod # change the permission 
- chown # change the owner
- sudo  # similar to super admin in windows 

### THE VI
- :number <to show the line number in vi> 
- ESC <move between visual mode and insert mode> 
- insert mode <ESC> < a, i >
- visual mode <ESC>

####  to move cursor in visual mode  
- h,j,k,l < **move between text** > 
- h < **move left LEFT ARROW** > 
- j < **move down DOWN ARROW** >
- k < **move up UP ARROW** >
- l < **move right RIGHT ARROW** > 
- undo < type **u** > 
- copy < type **yy** > 
- cut < type **dd** > 
- paste <type **p** > 
- delete < per line **dd** > < per word **x** > 
- search < **/world** >
- search and replace < **:%s/old_text/new_text/g** >
- advance search < **:start,ends/old_text/new_text/g** >
- save and exist file < **:wq** > 
- exist <**:q**> 

### Bash Shell 
variable: in Shell 
```
VAR=10
echo $VAR
```

check for directory -d 
check for file -f 

- IF 
```
PATH=$HOME/folder
if [ -d $PATH] then, 
   echo "Found the folder $PATH
fi
```
- FOR 
```
for x in [1 2 3 4 5]
do
   echo $x 
done
```



