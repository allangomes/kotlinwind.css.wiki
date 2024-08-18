## Tokens

```kotlin
blue[I500]                        // background-color: #EF4444;
...see more in colors

image[IMAGE_URL]                  // background-image: url('IMAGE_URL')
image_none                        // background-image: none

origin_border                     // background-origin: border-box
origin_padding                    // background-origin: padding-box
origin_content                    // background-origin: content-box

bottom                            // background-position: bottom;
center                            // background-position: center;
left                              // background-position: left;
left_bottom                       // background-position: left bottom;
left_top                          // background-position: left top;
right                             // background-position: right;
right_bottom                      // background-position: right bottom;
right_top                         // background-position: right top;
top                               // background-position: top;

repeat                            // background-repeat: repeat;
no_repeat                         // background-repeat: no-repeat;
repeat_x                          // background-repeat: repeat-x;
repeat_y                          // background-repeat: repeat-y;
repeat_round                      // background-repeat: round;
repeat_space                      // background-repeat: space;

auto                              // background-size: auto;
cover                             // background-size: cover;
contain                           // background-size: contain;
```

## Example
```kotlin
kw.inline { background.blue[I500].image[IMAGE_URL].origin_padding.center.no_repeat.auto }
```