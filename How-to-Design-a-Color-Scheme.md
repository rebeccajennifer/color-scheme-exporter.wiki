# How to Design a Color Scheme

This page describes what you should take into account when designing a terminal color scheme. The guidelines here are based on my own experiences and preferences.

There are many more comprehensive resources on the internet that describe how to make aesthetically pleasing color schemes using different color models (e.g. [Let's Create a Terminal Color Scheme](https://hamvocke.com/blog/lets-create-a-terminal-color-scheme/)) . This wiki page describes the simple approach that is used in the color palette generate feature of my color scheme creator tool.

---
## Background

The 16 colors are "regular" and "bright" versions of:
- Black
- Red
- Green
- Yellow
- Blue
- Magenta
- Cyan
- White

The ANSI color codes for each of these colors are listed below. The numbers listed for each column correspond with "regular" and "bright" colors, respectively. E.g. the ANSI 16 color codes for regular red and bright red are `31` and `91` respectively.

Color     | ANSI 16    | ANSI 256
-|-|-
`black`   | `30`, `90` | `0`, ` 8`
`red`     | `31`, `91` | `1`, ` 9`
`green`   | `32`, `92` | `2`, `10`
`yellow`  | `33`, `93` | `3`, `11`
`blue`    | `34`, `94` | `4`, `12`
`magenta` | `35`, `95` | `5`, `13`
`cyan`    | `36`, `96` | `6`, `14`
`white`   | `37`, `97` | `7`, `15`

---
## Guidelines

Per my guidelines, there should be an appropriate level of contrast between the foreground (text) color and background color. In addition, (with the exception of white and black) the saturation and value levels for the set of regular colors should be the same. Similarly, the saturation and value levels for the set of bright colors should be the same.

The contrast between two colors are determined by hue, saturation, and value where:
Term | Definition
-|-
Hue        | The color on the color wheel
Saturation | The vibrancy of a color, e.g. baby blue is less saturated than royal blue
Value      | The lightness of a color, e.g. baby blue has a greater value than midnight blue

## Value
Color scheme theme files that are read by most terminal programs use the RGB over HSV representation colors. The value of a color is determined by the highest value between the red, green, and blue values used to describe a color.

For example, if a color is defined by

```
Red:   0xD7
Green: 0x5F
Blue:  0xAF
```

The value of red will determine the value of the color.

## Saturation

To make a cohesive terminal color scheme, the values of all regular colors should be the same, and the values of all bright colors should be the same.