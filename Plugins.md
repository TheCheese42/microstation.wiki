# Plugins

## Overview

Microstation automatically imports plugins from the plugin directory. Those can be used to add custom devices, signals, slots, managers and auto activators.

## Plugin Directory

The plugin directory lies at the data folder Microstation uses. According to the [Qt Docs](https://doc.qt.io/qt-6/qstandardpaths.html), the path is as follows:

- Linux and other UNIX systems: One of `~/.local/share/Microstation`, `/usr/local/share/Microstation`, `/usr/share/Microstation`
- Windows: One of `C:/Users/<USER>/AppData/Roaming/Microstation`, `C:/ProgramData/Microstation`, `<APPDIR>`, `<APPDIR>/data`, `<APPDIR>/data/Microstation`
- macOS: One of "~/Library/Application Support/Microstation", "/Library/Application Support/Microstation". "<APPDIR>/../Resources"

Inside that folder, Microstation generates a `Plugin/` folder where plugin files can be input.

Plugin files are regular Python files accessing the Microstation Plugin API.

## Examples

The Following Sections will show examples of Plugins for each thing that can be added.

### Devices

Let's start by adding a simple device.

Our test device will be an inverted button, meaning if the hardware signals a HIGH event, the button will instead emit the digital_low signal, and the other way around.

```py
from typing import Literal

# Import relevant parts of the Plugin API
from microstation.plugin_api import (Component, Device, Pin, Tag,
                                     register_device)


@register_device  # Register our device so Microstation can find it later.
class InvertedButton(Device):  # Define our new device subclass.
    NAME = "Inverted Button"  # Set a name for our device.
    TAGS = [Tag.INPUT, Tag.DIGITAL]  # The device is an input device, returning only HIGH and LOW.
    # There's only one pin, which is the input pin. It has the debounce property (see below).
    PINS = [Pin(type="digital", io_type="input", properties=["debounce"])]
    CONFIG = {
        # Add a configuration entry. The user can change this value in the Component Editor.
        # Debounce time means that after a state change, no new states will be accepted for a short time to avoid jitter.
        "debounce_time": {
            "type": int, "default": 20, "min": 0, "max": 9999,
            "translation": "Debounce Time",
        }
    }
    CUSTOM_SIGNAL_HANDLER = True  # Our device needs to modify how signals are called (see below).

    @classmethod
    def custom_signal_handler(
        cls,
        component: Component,
        pin: Pin,
        mode: Literal["digital"] | Literal["analog"],
        state: int | float,
    ) -> None:
        # Microstation will call this method, instead of directly calling signals.
        # This allows us to modify how they are called.
        reversed_state = 0 if state else 1  # Emit the signals as if the state was the exact opposite.
        component.emit_signal("digital_changed", reversed_state)
        if reversed_state:
            component.emit_signal("digital_high", reversed_state)
        else:
            component.emit_signal("digital_low", reversed_state)
```

Now we can save this code to a file called, for example, `extra_devices.py` and put it into the plugin directory.

You can create one file per device, or just one file for all devices. You can even put devices and Signals/Slots/Managers into a single file. Microstation will simply load everything inside each file in the plugin directory.

### Signals, Slots and Managers

For the Signal, it will react to digital events and open a GitHub Repository of choice in the user's web browser.

The Slot will return a HIGH status whenever the computer cannot reach the internet.

The Manager will make a digital output device with a single pin, like an LED, blink in configurable intervals.

```py
import time
from collections.abc import Callable

from microstation.plugin_api import (Component, Param, SignalOrSlot, Tag,
                                     UniStr, plugin_log, register_signal_slot)
from microstation.utils import open_url, ping


@register_signal_slot  # Register our slot, so Microstation finds it.
class OpenGithubRepo(SignalOrSlot):
    NAME = "Open GitHub Repository"
    TAGS = [Tag.INPUT, Tag.DIGITAL]
    PARAMS = [
        Param(  # The user can configure the repository owner.
            name="user",
            desc="User",
            type_=str,
            default="",
            info={"tooltip": "GitHub username of the repository owner."},
        ),
        Param(  # The user can configure the repository name.
            name="repository",
            desc="Repository",
            type_=str,
            default="",
            info={"tooltip": "Name of the repository."},
        )
    ]

    def __init__(self) -> None:
        # Initialize the default values.
        self.user = ""
        self.repository = ""

    def call(self, signal_slot: str, value: int) -> None:
        # As simple as it gets.
        # The open_url() function opens the provided URL in the user's default web browser, in a different thread to prevent freezing Microstation.
        open_url(f"https://github.com/{self.user}/{self.repository}")


@register_signal_slot  # Register the slot.
class IsOffline(SignalOrSlot):
    NAME = "Is Offline"
    TAGS = [Tag.OUTPUT, Tag.DIGITAL]
    PARAMS = [
        # The user can configure the delay between checks.
        # Note that the slot is only called once every 0.1 seconds.
        Param(
            name="check_interval",
            desc="Check Interval",
            type_=float,
            default=0.0,
            info={"tooltip": "Delay between checks, in seconds."},
        )
    ]

    def __init__(self) -> None:
        self.check_interval = 0.0
        self.last_check = 0.0
        self.last_result = False

    def call(self, signal_slot: str) -> bool:
        if time.time() - self.last_check >= self.check_interval:
            self.last_check = time.time()
            if ping("8.8.8.8"):  # Ping 8.8.8.8 to see if the computer can access it.
                self.last_result = False
                return False
            else:
                self.last_result = True
                return True
        else:
            return self.last_result  # If the check cooldown isn't over yet, return the previous result.


@register_signal_slot  # Register our manager.
class Blink(SignalOrSlot):
    NAME = "Blink"
    TAGS = [Tag.OUTPUT, Tag.MANAGER]
    # We could limit this to LEDs, but it could work for other output devices as well.
    # DEVICES = ["LED"]
    # Se we enable all devices.
    DEVICES = [UniStr()]  # This string matches every device. Magic!
    PARAMS = [
        Param(
            name="high_duration",
            desc="High duration",
            type_=float,
            default=1.0,
            info={
                "min": 0.0,
                "tooltip": "How long the signal should be HIGH.",
            },
        ),
        Param(
            name="low_duration",
            desc="Low duration",
            type_=float,
            default=1.0,
            info={
                "min": 0.0,
                "tooltip": "How long the signal should be LOW.",
            },
        ),
    ]

    def __init__(self) -> None:
        self.high_duration = 1.0
        self.low_duration = 1.0
        self.last_started = 0.0
        self.is_high = False

    def call_manager(
        self,
        component: Component,
        write_method: Callable[[str], None],
    ) -> None:
        # Our Manager only works if the device has exactly one pin.
        # If that's the case, the pins name is set to "" by the device.
        pin = component.pins.get("")
        if pin is None:
            # Device has zero or multiple pins
            plugin_log(  # This will write to the Microstation log while adding a fancy plugin prefix.
                "Manager Blink can't operate on devices without default pin.",
                "ERROR",
            )
            return

        if self.is_high:
            if time.time() - self.last_started >= self.high_duration:
                self.last_started = time.time()
                self.is_high = False
                write_method(f"WRITE DIG {pin:0>3} 0")
        else:
            if time.time() - self.last_started >= self.low_duration:
                self.last_started = time.time()
                self.is_high = True
                write_method(f"WRITE DIG {pin:0>3} 1")
```

That's how we create Signals, Slots and Managers.

They can now be saved to a file, which is then put into the plugins folder.

### Auto Activators

Just like we did with a Slot in the last section, this time we will implement an auto activator that can activates a certain profile whenever the computer is offline.

```py
import time

from microstation.plugin_api import register_auto_activator
from microstation.utils import ping

is_offline_last_check: float = 0.0
is_offline_last_result: bool = False


# Register our auto activator.
# This time we need to provide some parameters.
# The first is the display name of the activator. It will be shown in the Profile Editor.
# The second is a dict of parameter names and their type.
# It's used as a configuration for the auto activator, just like the PARAMS list for Signals, Slots and Managers.
@register_auto_activator("Is Offline", {"check_interval": float})
def is_offline(check_interval: float) -> bool:
    global is_offline_last_check
    global is_offline_last_result
    if time.time() - is_offline_last_check >= check_interval:
        is_offline_last_check = time.time()
        if ping("8.8.8.8"):
            is_offline_last_result = False
            return False
        else:
            is_offline_last_result = True
            return True
    else:
        return is_offline_last_result
```

That one was fairly simple.

This one too can be saved to a file and put into the plugins directory.

When next loading Microstation, all the newly created things will be loaded automatically and can be used like any built-in feature.

## Removing Pugins

Plugins can be removed by deleting them from the plugins folder.

When a feature provided by a Plugin is still in use, it will automatically be removed the next time Microstation tries to access it.