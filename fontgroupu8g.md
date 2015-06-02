

# Reference

These fonts are part of u8glib and ucglib.

# Copyright

Public domain, created by the author of u8glib and ucglib.

# Font Details

## m2icon
![font/ucg_font_m2icon_5.png](font/ucg_font_m2icon_5.png)

![font/ucg_font_m2icon_7.png](font/ucg_font_m2icon_7.png)

![font/ucg_font_m2icon_9.png](font/ucg_font_m2icon_9.png)

## u8glib\_4

### Transparent
![font/ucg_font_u8glib_4_tf.png](font/ucg_font_u8glib_4_tf.png)
![font/ucg_font_u8glib_4_tr.png](font/ucg_font_u8glib_4_tr.png)

### Common Height
![font/ucg_font_u8glib_4_hf.png](font/ucg_font_u8glib_4_hf.png)
![font/ucg_font_u8glib_4_hr.png](font/ucg_font_u8glib_4_hr.png)

### Notes

| Build Mode | Font Purpose | Description |
|---------------------|---------------------|-----------------|
| 0 | `t` | Transparent font, use together with `UCG_FONT_MODE_TRANSPARENT`. `t` is identical to `h` but font size is smaller. |
| 1 | `h` | All glyphs have common height, use together with `UCG_FONT_MODE_TRANSPARENT` and `UCG_FONT_MODE_SOLID`. |
| 2 | `m` | All glyphs have common height and width (monospace), use together with `UCG_FONT_MODE_TRANSPARENT` and `UCG_FONT_MODE_SOLID`. |
| 3 | `8` | All glyphs have common height and width, use together with `UCG_FONT_MODE_TRANSPARENT` and `UCG_FONT_MODE_SOLID`. Height and width are devisible by 8. |

| Font Char Set | Description |
|---------------------|-----------------|
| `f` | The font includes all glyphs of the original font (up to 256). |
| `r` | Only glyphs on the range of the ASCII codes 32 to 127 are included in the font. |
| `n` | Only numbers and extra glyphs for writing date and time strings are included in the font. |
