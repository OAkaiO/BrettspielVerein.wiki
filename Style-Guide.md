# Overview

This project uses [Nuxt UI](https://ui.nuxt.com/), which in turn uses [Tailwindcss](https://tailwindcss.com/). This CSS framework is based on utility classes, that represent different CSS properties, from padding and margin to colors and display modes.

Since these classes have different variants (e.g. for different amounts of padding) and all of them are freely usable everywhere, we should make sure that we do use the same values for different classes everywhere for a consistent look.

# Default Values
## Padding and margin
Border spacing should use value 4. Classes such as 
* `p-4`
* `py-4`
* `mx-4`
* etc...

Regarding the use of this size in custom CSS, this represents `calc(var(--spacing) * 4)`, which can be used as well.

## Flex
Flex spacing is handled with the `gap-*` classes, and we are using `gap-4` as default size.

## Border radius
Rounded borders are using the `xl` variant. Therefore we use classes and variables like
* `rounded-xl`
* `--radius-xl`

`rounded-full` is appropriate for text fields and pill-like structures to get fully rounded sides.

# Changes from the default
The default might not look good everywhere, especially when we get to smaller elements. Therefore, we allow deviation from the defaults when reasonable. These are listed in the following chapters

## `gap` differences
In the event cards, `gap-4` makes the distance between the pill and the header awkwardly large. Therefore we use `gap-2`. 

In the location box in the map wrapper, the text is very small. Therefore a value of `gap-1` is appropriate.

## `padding` differences
In the footer, our goal is to actually push the content down into the colorful wave. Therefore, we need a bigger padding. `pt-10` is used.

The Map wrapper has a small text box that holds the name and address of the location. Due to it's size, it's enough to use `p-2` to have an aesthetic look.