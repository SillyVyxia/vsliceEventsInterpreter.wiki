A simple little breakdown of what all the functions do and such

# CALLBACKS
### `onVSliceEvent(name:String, values:Object, strumTime:Float)`
Gets called right before event execution.
### `onVSliceEventPost(name:String, values:Object, strumTime:Float)`
Ditto, but after everything has been executed.
### `onVSliceEventPushed(name:String, values:Object)`
Called once an event has been created.
### `onVSliceEventPushedUnique(name:String, values:Object)`
Ditto, but only once per event.

# FUNCTIONS
### `charPlayAnim(char:Dynamic, anim:String, ?force:Bool = false)`
Similar to playAnim, except it waits until a beat has been hit to check if the animation has ended.
### `tweenCameraZoom(?zoom:Float = 1, ?duration:Float = 1, ?ease:String = 'linear')`
Tweens the current camera zoom to a new value.
### `tweenCameraToChar(char:Dynamic, ?duration:Float = 1, ?ease:String = 'CLASSIC', ?x:Float = 0, ?y:Float = 0)`
Tweens the current camera position to a different character.
### `tweenCameraPos(?x:Float = 0, ?y:Float = 0, ?duration:Float = 1, ?ease:String = 'CLASSIC')`
Ditto. but for a specific X and Y value.
### `setCameraPos(x:Float, y:Float)`
Sets the current camera position.
### `getCameraPosX():Float`
Gets the current X position of the camera.
### `getCameraPosY():Float`
Ditto, but for Y.
### `triggerVSliceEvent(name:String, values:Object)`
Manually triggers a V-Slice event to occur.
### `setCameraZoom(zoom:Float)`
Sets the current camera zoom.
### `getCameraZoom():Float`
Gets the current camera zoom.