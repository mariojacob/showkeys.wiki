## Simple output

Outputs a single symbol.

```
// Example to output a T
[skey k="T"]
```

## Multiple outputs

To output a key combination with a shortcode, use this notation.

By default, the individual symbols are separated from one another with a “+” separator.

This separator can be changed in the settings.

```
// Example to output a Alt Shift T
[skey k="Alt+Shift+T"]
```

## Others

If you want to output `Alt Shift +`, but your separator symbol is "+", then you can use the option `s="#"` to change the separator symbol to "#" or any other character for this shortcode output only.

```
// Example to output a Alt Shift +
[skey k="Alt#Shift#+" s="#"]
```