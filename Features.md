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
```
```kotlin
image_none                        // background-image: none
```

### Background Origin

```kotlin
origin_border                     // background-origin: border-box
```
```kotlin
origin_padding                    // background-origin: padding-box
```
```kotlin
origin_content                    // background-origin: content-box
```

### Background Position

```kotlin
bottom                            // background-position: bottom;
```
```kotlin
center                            // background-position: center;
```
```kotlin
left                              // background-position: left;
```
```kotlin
left_bottom                       // background-position: left bottom;
```
```kotlin
left_top                          // background-position: left top;
```
```kotlin
right                             // background-position: right;
```
```kotlin
right_bottom                      // background-position: right bottom;
```
```kotlin
right_top                         // background-position: right top;
```
```kotlin
top                               // background-position: top;
```

### Background Repeat

```kotlin
repeat                            // background-repeat: repeat;
```
```kotlin
no_repeat                         // background-repeat: no-repeat;
```
```kotlin
repeat_x                          // background-repeat: repeat-x;
```
```kotlin
repeat_y                          // background-repeat: repeat-y;
```
```kotlin
repeat_round                      // background-repeat: round;
```
```kotlin
repeat_space                      // background-repeat: space;
```

### Background Size

```kotlin
auto                              // background-size: auto;
```
```kotlin
cover                             // background-size: cover;
```
```kotlin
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
```
```kotlin
end[SIZE]                         // border-inline-end-width: {SIZE}px
```
```kotlin
top[SIZE]                         // border-top-width: {SIZE}px
```
```kotlin
right[SIZE]                       // border-right-width: {SIZE}px
```
```kotlin
bottom[SIZE]                      // border-bottom-width: {SIZE}px
```
```kotlin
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
```
```kotlin
auto                              // flex: 1 1 auto;
```
```kotlin
initial                           // flex: 0 1 auto;
```
```kotlin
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
```
```kotlin
grow_0                            // flex-grow: 0;
```

### Flex Shrink
```kotlin
shrink                            // flex-shrink: 1;
```
```kotlin
shrink_0                          // flex-shrink: 0;
```

### Flex Wrap
```kotlin
wrap                              // flex-wrap: wrap;
```
```kotlin
wrap_reverse                      // flex-wrap: wrap-reverse;
```
```kotlin
nowrap                            // flex-wrap: nowrap;
```