All text can be formatted in HTML. To know more about what's acceptable and not, see [Qt's documentation page.](https://doc.qt.io/qt-6/richtext-html-subset.html)

## Type: `title` or `heading`
A title or heading... :O
* `text` string: The heading text. **Required.**

⚠ Titles and headings have different sizes! Title is the largest one, heading is smaller.

## Type: `text`
Shows text. Wow! Any links in the text can be clicked.
* `text` string: Text to show. Can be formatted. **Required.**

## Type: `image`
Renders a cool picture.
* `file` string: Local path (in the archive) to the image. **Required.**
  * for example `assets/my_pack_logo.png` or `pack.png`
* `width` int: Scale the image to this width, in pixels.
* `height` int: Scale the image to this height, in pixels.

## Type: `number` or `value`
The quintessential config option. Allows the user to modify a number. In the interface this is done using a [spinbox](https://doc.qt.io/qt-6/qspinbox.html).
* `text` string: The option description. **Required.**
* `method` string: The method to insert the input into. **Required.**
* `value` object: Describes the value to accept as input. **Required.**
  * `type` string: Either `int`, `percent` or `float`. `percent` converts into float on export, but renders differently. **Required.**
  * `default` n: The default value.
  * `range` list: The range of acceptable values. A list of two options, the minimum and maximum, in that order. Both are inclusive.
  * `step` n: The amount to add/subtract when the up/down arrow is pressed. Does not affect what the user can type in manually.
  * `suffix` string: The suffix to add at the end of the number. Purely visual. Percentages use %, but this can be overwritten.

Example:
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
        "method": "continent_scale"
    },
```
## Type: `slider`
A slider that allows the user to select a number from a range.
* `text` string: The option description. **Required.**
* `method` string: The method to insert the input into. **Required.**
* `value` object: Describes the value to accept as input. **Required.**
  * `type` string: Either `int`, `percent`. `percent` converts into a float on export. **Required.**
  * `default` int: The default value.
  * `range` list: The range of acceptable values. A list of two options, the minimum and maximum, in that order. Both are inclusive.

## Type: `switch`
A button that the user can enable or disable. Work in progress, shouldn't be used now. If you do, know that the output is an integer - either 1 (enabled) or 0 (disabled).
* `text` string: The option description. **Required.**
* `method` string: The method to insert the input into. **Required.**