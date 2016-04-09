The **TankLight** module can be used to play an animation when resources in a part get below a threshold, and play it in reverse when the resource get back above that threshold.

| PROPERTY        | DEFAULT       | DESCRIPTION
| :-:             | :-:           | ---
| animation_name  |               | name of the animation to play
| resource_name   |               | name of the resource to check
| threshold       | *0.15*        | threshold in proportion to capacity [0..1]
