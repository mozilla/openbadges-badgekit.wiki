A description of the JSON file used to configure BadgeStudio's visual badge design options.

An example:

```
{
  "shapes": {
    "shape1": {
      "image": "shape1.png",
      "iconLayout": {
        "center": "50,50",
        "scale": "0.9"
      },
      "borders": [
        "shape1border1.png",
        "shape1border2.png"
      ],
      "texts" : [
        {
          "name": "text1",
          "center": "50,50"
        },
        {
          "name": "text2",
          "center": "70,50",
          "scale": "0.9"
        }
      ],
      "backgrounds": [
        {
         "name": "back1",
         "center": "60,50",
         "scale": "1.0"
        }, 
        {
          "name": "back2"
        }
      ]
    },
    "shape2": {
      "image": "shape2.png",
      "backgrounds": [
        {
          "name": "back1"
        },
        {
          "name": "back3"
        }
      ]
    }
  },
  "backgrounds": {
    "back1": {
      "image": "back1.png"
    },
    "back2": {
      "image": "back2.png"
    }
  },
  "texts": {
    "text1": {
      "font": "myfont.svg",
      "lineWidth": "100",
      "align": "center",
      "alignPoint": "50,50",
      "maxSize": "20",
      "minSize": "10",
      "background": {
        "image": "fontback1.png",
        "center": "50,50"
      }
    },
    "text2": {
      "font": "myfont.svg",
      "lineWidth": "200",
      "align": "left",
      "alignPoint": "0,25",
      "maxSize": "24",
      "minSize": "10"
    }
  },
  "colors": [
    ["#FFFFFF", "#AAAAAA", "#000000"],
    ["#000000", "#AAAAAA", "#FFFFFF"]
  ]
}
```