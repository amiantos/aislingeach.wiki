# Alpha Checklist

If you want to be really thorough at testing Aislingeach, here's a checklist.

## Generation Screen
- [ ] Clicking "Generation" creates an image, even without login
- [ ] Tapping in the prompt area brings up keyboard and allows editing
- [ ] Tapping outside of prompt area dismisses keyboard
- [ ] After generating an image, the Favorite and Delete buttons activate
- [ ] Favorite button presses will change button icon and image appears as favorite in Gallery
- [ ] After generating an image, delete button deletes the image
  - [ ] Deleted image is removed from Gallery view as well
  - [ ] After deleting image, Delete and Favorite buttons are deactivated
- [ ] You can freely drag width/height sliders from 64 to 2048
  - [ ] Aspect ratio button dynamically updates with current aspect ratio
  - [ ] Swap button swaps the width and height automatically
- [ ] Lock ratio button locks the current aspect ratio (as best it can)
  - [ ] With aspect ratio locked, the sliders will not allow you to break out of current 'distance' between each slider
  - [ ] Swap button maintains aspect ratio and keeps lock
- [ ] Once lock is removed, both sliders can be moved freely
- [ ] If you attempt an obviously NSFW generation, you will get a "(Code 42)" error message
- [ ] Pressing "Dream" after generating an image will generate you a new one
- [ ] After generating an image, the image appears in the Gallery view