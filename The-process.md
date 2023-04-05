The process can be described as below (`pressed_keys` is a list containing pressed keys):
1. Capture the key event
2. Call the callback with the key
3. Key check 
4. Add key into `pressed_keys` 
5. Check if `pressed_keys` is equal to `trigger_keys`:
    * Yes:
        * Release the currently pressed key
        * (Optional) Press Backspace n times (n equal to `trigger_keys` length)
        * Start a new thread pressing the key
        * Clear the `pressed_keys` list
        * Return
    * No: Continue
6. Check if `pressed_keys` length is greater or equal to `trigger_keys` length:
    * Yes:
        * Removes n first keys in `pressed_keys` (n is 1 + the subtraction of `trigger_keys` length and `pressed_keys`)
        * Return
    * No: Continue
7. Start a new thread waiting `max` delay then remove the pressed key from `pressed_keys` list
8. Go to 1.