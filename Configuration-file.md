You can find an example in the project root, but here's the gist of it:

```json
{
    "delay": {
        "min": 0,
        "max": 0.4
    },
    "keys": [
        {
            "key": "p",
            "trigger": [
                "[",
                "["
            ]
        }
        ...
    ]
}
```
Where delay defines the delay between key press that user can do, `min` is the minimum value for the loop key check to delay, and `max` is the maximum value between key press.