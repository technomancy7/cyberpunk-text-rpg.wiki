
# Dev Notes
This code is written as if it's contained within the Main state class, so `self` always refers to that.

## Events
How to do certain things.
```py
# Events
def event_fn(self, **data):
    print(f"Event has been triggered with data {data}")
    self.log(f"Message: {data['message']}")

self.set_event(obj, "event_type", "event_name")
self.events["event_name"] = self.event_fn

# source and message are optional keywords. Any optional keywords passed to trigger_event will be passed to the event itself.
self.trigger_event(obj, "event_type", source=obj, message="This event was triggered as a test!")

## Teleporters
obj['data']['exit'] = {"map": "exit map tag", "pos": [7, 1]}
self.set_event(obj, "on_player", "teleport")
```

## AI scripts
Defining behavior of entities
```py
# AI scripts
obj['ai_scripts']['field'] = ["l", "l", "l", "r", "r", "r"]
# object will pace left and right
# @todo each "turn" triggered when player takes an action, run move_entity on entry[0], then move 0 to the end

```

## Item use and custom status screens

```py
c = self._entity(tag="communicator", sprite="circle", x=3, y=3, name="Communicator", solid=False, 
                   properties=["inventory"], weight=1, events={"use": "use_com"},
                    description="A communication device.")
self.set_zone(c, "the_bar")

def com_screen(main):
    self.write_bmp(50, 1, f"Communicator v0.1")


def use_com(**args):
    self.new_status_screen(com_screen, closable=True)
self.global_functions["use_com"] = use_com

```

# Custom world support
WIP. Eventually the engine will be able to support custom created worlds using the same python API that generates the main world.