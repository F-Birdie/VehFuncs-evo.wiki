# VehFuncs Light
Copies the exact same features from JuniorDjjr´s [VehFuncs](https://github.com/JuniorDjjr/VehFuncs), leaving out all the unnecessary bloat features:

## 1. f_class (no ? conditions)
[Source](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Recursive-Extras#class-selection)

## 2. f_extras
[Source](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Recursive-Extras#basics)

`f_extras` is a "trigger", that is, a node that represents the starting point; it will always be visible, however, there doesn't have to be any model inside it, it can simply be a dummy (an empty node).
All childs of `f_extras` will be considered "extras". Note that they can have absolutely any name, don't need to be called "extras" as in the image above.

## 3. f_wheel
[Source](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Variable-Wheels)

## 4. f_spoiler
[Source](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Tuning-spoiler-fix)

## 5. f_hitch
[Source](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Functional-Hitch)

With an additional improvement: 
Press and hold `"Look left"`+`"Look right"`+`"Handbrake"`(Q+E+Space) to decouple the trailer

## 6. f_gear / f_spin / f_fan
[Source](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Spinning-Parts)

## 7. f_gas / f_brake
[Source](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Rotating-with-pedals)

## 8. Popup headlights: f_popl / f_popr
[Source](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-%22Pop-up%22-headlights)

## 9. _cl= colors
[Source](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Characteristics#_clidididid)

## 10. _pj= paintjobs
[Source](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Characteristics#_pjid)

## 11. Digit TXD paintjobs
[Source](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Paintjobs-on-digit-terminated-vehicles#how-to-fix)

## 12.  _se= engine sound
[Source](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Characteristics#_seidid)

# VehFuncs Evolution
Unfortunately JuniorDjjr stopped developing new features many years ago. Some of the features I suggested many years ago, now I finally made them by myself.

## 1.  IVF Light Fix
Fixes coronas left behind when VehFuncs frees unselected extra frames that IVF still holds pointers to.
Also corrects light positions when a light dummy is nested under a moving car node (bonnet, boot, doors, bumpers, etc.). 
Before it required to manually add double coordinates to get correct positions.

* No model changes required.
* Uses a hardware breakpoint on CCoronas::RegisterCorona (no permanent code patches).

## 2.  Moving Light Dummies
Light dummies parented to moving parts (bonnet, boot, doors) follow those parts in real time.

Supported dummy names (standard):

* headlights / headlights2
* taillights / taillights2

Parent the dummy under the moving part (bonnet_dummy, boot_dummy, door_*_dummy, etc.).
Lights are automatically switched off (coronas + lit texture) when the carrying part is damaged or missing.

## 3.  Door Overrides
Single system that handles both angle overrides and sliding doors.
### Angle override (f_ang=)
Place on the parent of a door / bonnet / boot dummy:
`f_ang=90`

Sets the open angle in degrees (signed). Cars only.
### Sliding doors (f_sld=)
Place on the parent of a door dummy:
`f_sld=0.0,0.6,0.0`

Offset in local space (x,y,z). Supports multi-axis movement with automatic speed weighting so smaller axes finish first. Works on cars and helicopters.

Heli support includes the standard ProcessOpenDoor vtable hook and pool walk so doors update correctly even when the player is not the driver.

## 4.  Belt & Chain
UV scrolling for animated belts and chains. Unlike earlier attempts at this, it does not require multiple objects with small offsets, just a texture that tiles perfectly.

Name the frame:

`f_belt` — constant speed

`f_chain` — speed increases with gas pedal

Optional multiplier:
Just like VehFuncs: `_mu=1.5`

Scanned once per model and cached. Advances only once per model per frame so speed stays consistent regardless of camera angle.
