<br/>

# Background

### Background Color
```kotlin
blue[I500]                        // background-color: #EF4444;
...
```
_see more in [colors]()_


### Background Image
```kotlin
image[IMAGE_URL]                  // background-image: url('IMAGE_URL')
image_none                        // background-image: none
```

### Background Origin

```kotlin
origin_border                     // background-origin: border-box
origin_padding                    // background-origin: padding-box
origin_content                    // background-origin: content-box
```

### Background Position

```kotlin
bottom                            // background-position: bottom;
center                            // background-position: center;
left                              // background-position: left;
left_bottom                       // background-position: left bottom;
left_top                          // background-position: left top;
right                             // background-position: right;
right_bottom                      // background-position: right bottom;
right_top                         // background-position: right top;
top                               // background-position: top;
```

### Background Repeat

```kotlin
repeat                            // background-repeat: repeat;
no_repeat                         // background-repeat: no-repeat;
repeat_x                          // background-repeat: repeat-x;
repeat_y                          // background-repeat: repeat-y;
repeat_round                      // background-repeat: round;
repeat_space                      // background-repeat: space;
```

### Background Size

```kotlin
auto                              // background-size: auto;
cover                             // background-size: cover;
contain                           // background-size: contain;
```

### Example
```kotlin
kw.inline { background.blue[I500].image[IMAGE_URL].origin_padding.center.no_repeat.auto }
```
<br/>

---

<br/>

# Border

### border color
```kotlin
gray[I200]                        // border-color: #E5E7EB;
...
```
...see more in [colors]()

### border radius
```kotlin
rounded[SIZE]                     // border-radius: {SIZE}rem
```
```kotlin
rounded_s[SIZE]                   // border-start-start-radius: {SIZE}rem
                                  // border-end-start-radius: {SIZE}rem
```
```kotlin
rounded_e[SIZE]                   // border-start-end-radius: {SIZE}rem
                                  // border-end-end-radius: {SIZE}rem
```
```kotlin
rounded_t[SIZE]                   // border-top-left-radius: {SIZE}rem
                                  // border-top-right-radius: {SIZE}rem
```
```kotlin
rounded_r[SIZE]                   // border-top-right-radius: {SIZE}rem
                                  // border-bottom-right-radius: {SIZE}rem
```
```kotlin
rounded_r[SIZE]                   // border-bottom-right-radius: {SIZE}rem
                                  // border-bottom-left-radius: {SIZE}rem
```
```kotlin
rounded_l[SIZE]                   // border-top-left-radius: {SIZE}rem
                                  // border-bottom-left-radius: {SIZE}rem
```
```kotlin
rounded_ss[SIZE]                  // border-start-start-radius: {SIZE}rem
```
```kotlin
rounded_se[SIZE]                  // border-start-end-radius: {SIZE}rem
```
```kotlin
rounded_ee[SIZE]                  // border-end-end-radius: {SIZE}rem
```
```kotlin
rounded_es[SIZE]                  // border-end-start-radius: {SIZE}rem
```
```kotlin
rounded_ee[SIZE]                  // border-end-end-radius: {SIZE}rem
```
```kotlin
rounded_tl[SIZE]                  // border-top-left-radius: {SIZE}rem
```
```kotlin
rounded_tr[SIZE]                  // border-top-right-radius: {SIZE}rem
```
```kotlin
rounded_br[SIZE]                  // border-bottom-right-radius: {SIZE}rem
```
```kotlin
rounded_bl[SIZE]                  // border-bottom-left-radius: {SIZE}rem
```

### border width

```kotlin
[SIZE]                            // border-width: {SIZE}px
```
```kotlin
x[SIZE]                           // border-left-width: {SIZE}px
                                  // border-right-width: {SIZE}px
```
```kotlin
y[SIZE]                           // border-top-width: {SIZE}px
                                  // border-bottom-width: {SIZE}px
```
```kotlin
start[SIZE]                       // border-inline-start-width: {SIZE}px
end[SIZE]                         // border-inline-end-width: {SIZE}px
```
```kotlin
top[SIZE]                         // border-top-width: {SIZE}px
right[SIZE]                       // border-right-width: {SIZE}px
bottom[SIZE]                      // border-bottom-width: {SIZE}px
left[SIZE]                        // border-left-width: {SIZE}px
```

### Example
```kotlin
kw.inline { border[XL].y[0].rounded[SM].gray[I300] }
```
<br/>

---

<br/>

# Box

### Box Decoration Break
```kotlin
decoration_clone                  // box-decoration-break: clone;
```
```kotlin
decoration_slice                  // box-decoration-break: slice;
```

### Box Decoration
```kotlin
border                            // box-sizing: border-box;
```
```kotlin
content                           // box-sizing: content-box;
```
<br/>

---

<br/>

# Flex

### Flex
```kotlin
fill                              // flex: 1 1 0%;
auto                              // flex: 1 1 auto;
initial                           // flex: 0 1 auto;
none                              // flex: none;
```

### Flex Direction
```kotlin
row                               // display: flex;  -- applied when direction is defined
                                  // flex-direction: row;
```
```kotlin
col                               // display: flex;  -- applied when direction is defined
                                  // flex-direction: column;
```
```kotlin
row_reverse                       // display: flex;  -- applied when direction is defined
                                  // flex-direction: row-reverse;
```
```kotlin
col_reverse                       // display: flex;  -- applied when direction is defined
                                  // flex-direction: column-reverse;
```

### Flex Grow
```kotlin
grow                              // flex-grow: 1;
grow_0                            // flex-grow: 0;
```

### Flex Shrink
```kotlin
shrink                            // flex-shrink: 1;
shrink_0                          // flex-shrink: 0;
```

### Flex Wrap
```kotlin
wrap                              // flex-wrap: wrap;
wrap_reverse                      // flex-wrap: wrap-reverse;
nowrap                            // flex-wrap: nowrap;
```

### Align Items
See in [Commons](#)

### Gap
See in [Commons](#)

### Justify Content
See in [Commons](#)

### Order
See in [Commons](#)

<br/>

---

<br/>

# Font

### Font Family
```kotlin
sans                              // flex-family: ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";
```
```kotlin
serif                             // font-family: ui-serif, Georgia, Cambria, "Times New Roman", Times, serif;
```
```kotlin
mono                              // font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
```


### Font Size
```kotlin
size[SIZE]                        // font-size: 0.375 + ({SIZE} * 0.125) rem
                                  // line-height: 0.375 + ({SIZE} * 0.125) rem
```
```kotlin
size[XS]                          // font-size: 0.75rem;  line-height: 1rem;
size[SM]                          // font-size: 0.875rem; line-height: 1.25rem;
size[BASE]                        // font-size: 1rem;     line-height: 1.5rem;
size[LG]                          // font-size: 1.125rem; line-height: 1.75rem;
size[XL]                          // font-size: 1.25rem;  line-height: 1.75rem;
size[XL2]                         // font-size: 1.5rem;   line-height: 2rem;
size[XL3]                         // font-size: 1.875rem; line-height: 2.25rem;
size[XL4]                         // font-size: 2.25rem;  line-height: 2.5rem;
size[XL5]                         // font-size: 3rem;     line-height: 1;
size[XL6]                         // font-size: 3.75rem;  line-height: 1;
size[XL7]                         // font-size: 4.5rem;   line-height: 1;
size[XL8]                         // font-size: 6rem;     line-height: 1;
size[XL9]                         // font-size: 8rem;     line-height: 1;
```

### Font Style
```kotlin
italic                            // font-style: italic;
non_italic                        // font-style: normal;
```

### Font Variant Numeric
```kotlin
numeric_normal                    // font-variant-numeric: normal;
numeric_ordinal                   // font-variant-numeric: ordinal;
numeric_slashed                   // font-variant-numeric: slashed-zero;
numeric_lining                    // font-variant-numeric: lining-nums;
numeric_oldstyle                  // font-variant-numeric: oldstyle-nums;
numeric_proportional              // font-variant-numeric: proportional-nums;
numeric_tabular                   // font-variant-numeric: tabular-num;
numeric_diagonal_fractions        // font-variant-numeric: diagonal-fractions;
numeric_diagonal_fractions        // font-variant-numeric: diagonal-fractions;
```

### Font Weight
```kotlin
thin                              // font-weight: 100;
normal                            // font-weight: 400;
bold                              // font-weight: 700;
weight_100                        // font-weight: 100;
weight_200                        // font-weight: 200;
weight_300                        // font-weight: 300;
weight_400                        // font-weight: 400;
weight_500                        // font-weight: 500;
weight_600                        // font-weight: 600;
weight_700                        // font-weight: 700;
weight_800                        // font-weight: 800;
weight_900                        // font-weight: 900;
```


### Margin

```kotlin
[SIZE]                            // margin: {SIZE}px
```
```kotlin
x[SIZE]                           // margin-left: {SIZE}px
                                  // margin-right: {SIZE}px
```
```kotlin
y[SIZE]                           // margin-top: {SIZE}px
                                  // margin-bottom: {SIZE}px
```
```kotlin
start[SIZE]                       // margin-inline-start: {SIZE}px
end[SIZE]                         // margin-inline-end: {SIZE}px
```
```kotlin
top[SIZE]                         // margin-top: {SIZE}px
right[SIZE]                       // margin-right: {SIZE}px
bottom[SIZE]                      // margin-bottom: {SIZE}px
left[SIZE]                        // margin-left: {SIZE}px
```