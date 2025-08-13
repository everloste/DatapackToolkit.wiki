Widgets define the graphical user interface for the config.

Each widget is an object and requires the `type` key describing the widget type.

All text can be formatted in HTML. To know more about what's acceptable and not, see [Qt's documentation page.](https://doc.qt.io/qt-6/richtext-html-subset.html)


## Type: `title` or `heading`
A title or heading... woah.

* `text` string: The heading text. **Required.**

⚠ Titles and headings have different sizes! Title is the largest one, heading is smaller.


## Type: `text`
Shows text. Wow! Any links in the text can be clicked.

* `text` string: Text to show. Can be formatted. **Required.**


## Type: `image`
Renders a cool picture.

* `file` ***[required]*** - path to the image file (in the archive)
  * for example `assets/my_pack_logo.png` or `pack.png`
* `width` - scale the image to this width, in pixels (integer)
* `height` - scale the image to this height, in pixels (integer)


## Type: `number` or `value`
The quintessential config option. Allows the user to modify a number. In the interface this is done using a [spinbox](https://doc.qt.io/qt-6/qspinbox.html).

* `text` ***[required]*** - the description (string)
* `value` ***[required]*** - describes the value to accept as input {object}
  * `type` ***[required]*** - either `"int"`, `"percent"` or `"float"`. `"percent"` converts into a float on export, but is otherwise treated as an integer
  * `range` ***[required]*** - a list describing the range of acceptable values, the minimum and maximum, in that order, both **inclusive**
  * `default` ***[required]*** - the default value, default is the range minimum (integer/float)
  * `step` - the step interval, the default depends on value type (integer/float)
  * `suffix` - the suffix to add at the end of the number, purely visual; percentages use %, but this can be overwritten (string)
  * `decimals` - float only, the number of decimals to show (integer)
* `method` - the method to insert input into (string)
* `slots` - the slots to write input to (either single slot's name as string or list/array of slot names, without prefix)

An example:
```
    {
        "type": "number",
        "text": "This is a value edit! It supports percentages, integers and floats.",
        "value": {
            "type": "float",
            "default": 1,
            "range": [
                0.25,
                3
            ],
            "step": 0.05,
            "suffix": "x"
        },
        "method": "my_method"
    },
```


## Type: `slider`
A slider that allows the user to select a number from a range. Outputs either an integer or a float, depending on value type.

* `text` ***[required]*** - the description (string)
* `value` ***[required]*** - describes the value to accept as input {object}
  * `type` ***[required]*** - either `"int"` or `"percent"`. `"percent"` converts into a float on export, but is otherwise treated as an integer
  * `range` ***[required]*** - a list describing the range of acceptable values, the minimum and maximum, in that order, both **inclusive**
  * `default` ***[required]*** - the default value, default is the range minimum (integer)
  * `step` - the step interval, default is 1 (integer)
* `method` - the method to insert input into (string)
* `slots` - the slots to write input to (either single slot's name as string or list/array of slot names, without prefix)


## Type: `switch`
A button that the user can enable or disable. Only outputs `true` or `false`, but only if the user changed the state. If the state was unchanged, or changed back to default, there is no output from this widget.

* `text` ***[required]*** - the description (string)
* `value` ***[required]*** - describes the value to accept as input {object}
  * `default` ***[required]*** - the default state, either `1` or `0` 
  * `enabled_text` - the text to show when the switch is enabled (string)
  * `disabled_text` - the text to show when the switch is disabled (string)
* `method` - the method to insert input into (string)
* `slots` - the slots to write input to (either single slot's name as string or list/array of slot names, without prefix)
