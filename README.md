# Bell Schedule for TRMNL

a [TRMNL](https://usetrmnl.com/) plugin that shows where u are in the school day: what period it is, a big countdown to the next bell, whats up next, and a bar for how much of the day is done

**[TRMNL](https://usetrmnl.com/)** · [TRMNL framework docs](https://usetrmnl.com/framework) · [my other TRMNL plugin: Night Sky](https://github.com/hexa3/trmnl-night-sky) · [all my projects](https://sheheryar.xyz/projects)

## What is it?

TRMNL is an e-ink screen that sits on ur desk and shows plugins. this one is for school: glance at it and u know which class ur in, how many minutes are left, and whats next, without pulling out ur phone (which, in class, is the whole point).

## Layouts

| file | size | whats on it |
|---|---|---|
| [`src/full.liquid`](src/full.liquid) | 800x480 | the period, a mega countdown, next up and the day bar with labels on both ends |
| [`src/half_horizontal.liquid`](src/half_horizontal.liquid) | 800x240 | one row of class + countdown, then next up and the day bar |
| [`src/half_vertical.liquid`](src/half_vertical.liquid) | 400x480 | everything stacked, the countdown gets its own row |

all three use the TRMNL framework classes (`layout`, `value--mega`, `label--inverted`, `title_bar` and friends) so they look right on e-ink, and the countdown uses tabular numbers (`value--tnums`) so it doesnt wobble as the digits change.

when theres nothing to count down to (like after school), the progress bar is hidden and the screen goes into a calmer layout.

## Variables

the templates expect these from the plugin:

| variable | what it is |
|---|---|
| `bs_kicker` | small label above the headline |
| `bs_headline` | the big text, like the current period |
| `bs_detail` | an extra line under the headline (optional) |
| `bs_big`, `bs_unit` | the countdown number and its unit |
| `bs_next_label`, `bs_next` | whats up next |
| `bs_show_bar`, `bs_bar`, `bs_bar_left`, `bs_bar_right` | the day progress bar and its end labels |
| `bs_updated` | shown in the title bar |

## To be implemented

its a work in progress. the three layouts are here, but the part that works out the bs_ variables from a bell schedule isnt in the repo yet.

## Contact

if u have any questions [email me](mailto:hello@sheheryar.xyz) :)

---

[home](https://sheheryar.xyz) · [all projects](https://sheheryar.xyz/projects) · [repository](https://github.com/hexa3/bell-schedule)
