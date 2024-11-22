# Gnome Color Scheme

This page describes how to create a color scheme for GNOME terminal in Ubuntu.

## Identify profile id
From Bash, run the following:
```
> dconf list /org/gnome/terminal/legacy/profiles:/
:b1dcc9dd-5262-4d8d-a863-c897e6d979b9/
```
In this example, `b1dcc9dd-5262-4d8d-a863-c897e6d979b9` is the profile id.


## Load `.dconf` file
```
dconf load /org/gnome/terminal/legacy/profiles:/:<profile-id>/ < /path/to/file.dconf
```

For example, the full command might look like:
```
dconf load /org/gnome/terminal/legacy/profiles:/:b1dcc9dd-5262-4d8d-a863-c897e6d979b9/ < .themes/flux-dark.dconf
```

## Sample `dconf`
```
[/]
background-color='rgb(0, 0, 0)'
foreground-color='rgb(255, 255, 255)'
palette=['rgb(0, 0, 0)', 'rgb(255, 0, 0)', 'rgb(0, 255, 0)', 'rgb(255, 255, 0)',
        'rgb(0, 0, 255)', 'rgb(255, 0, 255)', 'rgb(0, 255, 255)', 'rgb(255, 255, 255)',
        'rgb(127, 127, 127)', 'rgb(255, 0, 0)', 'rgb(0, 255, 0)', 'rgb(255, 255, 0)',
        'rgb(0, 0, 255)', 'rgb(255, 0, 255)', 'rgb(0, 255, 255)', 'rgb(255, 255, 255)']

```

Note: You cannot reformat the `palette` variable to be defined on multiple lines

```
# 'palette' is in the following order:
#_________________________________
# COLOR           ANSI COLOR INDEX
#_________________________________
# Black                 30
# Red                   31
# Green                 32
# Yellow                33
# Blue                  34
# Magenta               35
# Cyan                  36
# White                 37
# Bright Black          90
# Bright Red            91
# Bright Green          92
# Bright Yellow         93
# Bright Blue           94
# Bright Magenta        95
# Bright Cyan           96
# Bright White          97
```