I don't really know why would you want this, but yes keymaer exposes KeyMap and Delay as an API for you to use in your application.

## class KeyMap(target_key: str, trigger_keys: list[str], delay: Delay, press_delay: Delay = None, remove: bool = True)

### method press_key() -> None
Press the target key with the delay `press_delay`

### method start_map() -> None
Starts mapping `trigger_keys` to `target_key`, once this process is started it cannot be stopped unless you exit the program.

## class Delay(min: float, max: float)

### staticmethod from_dict(delay_dict: dict) -> "Delay"
Convert the dict into a Delay class