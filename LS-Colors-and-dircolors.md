The shell environment variable `LS_COLORS` is used to display different file types with different colors when using the `ls` command. It is set from the `dircolors` command that is executed upon startup.

There are two ways to modify the file type display colors, i.e. the `LS_COLORS` environment variable:

1. Execute `dircolors` using a file that sets the colors.
2. Edit `LS_COLORS` directly.

---

## Using `dircolors`

### Default `dircolors`

You can see the default file type colors by executing

```bash
dircolors -p
```
### Change `LS_COLORS` Using `dircolors`

1. Save the output of `dircolors -p` to a file. In this example we are naming the file `.dircolors-mod`, but you can name your file whatever you'd like.

   ```bash
   dircolors -p > ~/.dircolors-mod
   ```

2. Edit `.dircolors-mod` using a preferred text editor.

3. Execute

   ```bash
   # This syntax works using bash and zsh
   eval `dircolors -b ~/.dircolors-mod`
   ```



### Test `dircolors` Output

Any modifications made to `.dircolors-mod` will be reflected in `LS_COLORS`. To test:

1. Add the following text to the end of `.dircolors-mod`

   ```bash
   .randomfiletype 01;35
   ```

1. Execute

   ```bash
   eval `dircolors -b ~/.dircolors-mod`
   ```

4. Print `LS_COLORS` to the screen.

   ```bash
   echo $LS_COLORS
   ```

5. Notice that the value `*.randomfiletype=01;35` is now shown at the end of the `LS_COLORS` printout.

6. Save a file with the name `.randomfiletype` and run the command

   ```bash
   ls --color=auto
   ```

   The file named `.randomfiletype` should be displayed in the color cyan.

---



You can set the LS_COLORS`

`LS_COLORS` uses the ANSI 16 Color Code, i.e.

| Code | Color Name  | Bright Version |
|------|-------------|----------------|
| 30   | Black       | 90             |
| 31   | Red         | 91             |
| 32   | Green       | 92             |
| 33   | Yellow      | 93             |
| 34   | Blue        | 94             |
| 35   | Magenta     | 95             |
| 36   | Cyan        | 96             |
| 37   | White       | 97             |

---

For LS colors to work inside and outside tmux:

In your .bash_profile or .bashrc
```bash
#________________________
export TERM="xterm-256-color"
```

This must be in your bash profile, and must execute at the beginning, or before .zshrc is executed

```bash
if command -v dircolors > /dev/null' then
  eval "$(dircolors -b)"
fi
```

To modify `dircolors`, on the command line, run

```bash
dircolors -p > ~/.dircolors
```

In your `.bash_profile` or `.bashrc` file add

```bash
eval "`dircolors -b ~/.dircolors`"
alias ls='ls --color=auto
```