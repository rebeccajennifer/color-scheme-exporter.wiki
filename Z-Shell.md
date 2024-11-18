# Z Shell

## `.zshrc`

### Use LS Colors for Tab Complete

Set `LS_COLORS` environment variable before this command:

```
zstyle ':completion:*' list-colors ${(s.:.)LS_COLORS}
```

### Manually Select Colors in `ls` Tab Complete

Only include these commands in your `.zshrc` if you would not like to use `LS_COLORS` for colors in tab complete.

Include a line like this one for each type of file format:
```
zstyle ':completion:*:default' list-colors "<file type>=<ANSI color code>"
```

Several file types and their abbreviations are listed below:
```
di: Directories                      
fi: Regular files                    
ln: Symbolic links                   
pi: Named pipes                      
so: Sockets                          
bd: Block devices                    
cd: Character devices                
or: Orphaned symbolic links          
mi: Missing files                    
ex: Executable files                 
mh: Multi-hard links                 
su: Setuid files                     
sg: Setgid files                     
tw: Sticky directories               
ow: Other writable files             
st: Sticky and other writable files
```

A sample block in your `.zshrc` file might look like this:
```
zstyle ':completion:*:default' list-colors "fi=32"  # Regular files                    
zstyle ':completion:*:default' list-colors "di=32"  # Directories                      
zstyle ':completion:*:default' list-colors "ln=36"  # Symbolic links                   
zstyle ':completion:*:default' list-colors "pi=33"  # Named pipes                      
zstyle ':completion:*:default' list-colors "so=35"  # Sockets                          
zstyle ':completion:*:default' list-colors "bd=33"  # Block devices                    
zstyle ':completion:*:default' list-colors "cd=31"  # Character devices                
zstyle ':completion:*:default' list-colors "or=31"  # Orphaned symbolic links          
zstyle ':completion:*:default' list-colors "mi=00"  # Missing files                    
zstyle ':completion:*:default' list-colors "ex=32"  # Executable files                 
zstyle ':completion:*:default' list-colors "mh=00"  # Multi-hard links                 
zstyle ':completion:*:default' list-colors "su=37"  # Setuid files                     
zstyle ':completion:*:default' list-colors "sg=37"  # Setgid files                     
zstyle ':completion:*:default' list-colors "tw=37"  # Sticky directories               
zstyle ':completion:*:default' list-colors "ow=37"  # Other writable files             
zstyle ':completion:*:default' list-colors "st=37"  # Sticky and other writable files  
```
