The shell environment variable `LS_COLORS` is used to display different file types with different colors. 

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