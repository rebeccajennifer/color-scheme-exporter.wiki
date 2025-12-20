The majority of the content of this page has been migrated to [this page](https://rebeccajennifer.com/reference/color-theme__reference/ls-colors.html)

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