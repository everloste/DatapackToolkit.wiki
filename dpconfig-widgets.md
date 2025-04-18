i'm writing this down so i know what i'm doing



### Type: `text`
Shows text.
* `text`: Text to show. May be formatted in HTML. **Required.**

### Type: `title` or `heading`
Essentially the same as type `text`, but a different size.
* `text`:  Text to show. May be formatted in HTML. **Required.**

⚠ Titles and headings have different sizes! Title is the largest one, heading is smaller.

### Type: `image`
Renders a picture.
* `file`: Local path (in the archive) to the image. **Required.**
* `width`: Scale the image to this width, in pixels.
* `height`: Scale the image to this height, in pixels.

### type: `number` or `value`
wip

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