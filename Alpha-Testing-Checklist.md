# Alpha Checklist

If you want to be really thorough at testing Aislingeach, here's a checklist.

> **⚠️ Last updated for TestFlight version 1.0 (2) ⚠️**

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

## Gallery View
- [ ] As you generate images, they appear here.
- [ ] Images are displayed to 'fill' the square, regardless of aspect ratio
- [ ] Tapping on an image loads Image Detail View
- [ ] Tapping "Prune" displays a warning message
  - [ ] Tapping "Cancel" on the warning does nothing
  - [ ] Tapping "OK" deletes all images that are not marked as a favorite
- [ ] On delete, the view animates fluidly and does not crash

## Image Detail View
- [ ] Image is displayed full-width
- [ ] Date image was created is displayed below
- [ ] Full request data sent to the horde is displayed in JSON and fixed-width font
- [ ] Share button brings up a share dialog where you can save image to photo library or share out
- [ ] Favorite button toggles favorite
  - [ ] Favorite toggle should update overlay icon in Gallery view
- [ ] Delete button should delete the image
  - [ ] On delete: the detail view dismisses automatically
  - [ ] On delete: the image disappears from Gallery view

## Rate View
- [ ] Default view displays a Start Rating button and introductory message
- [ ] When image loads, it resets UI (zeroes out the star bars and disables submit button)
- [ ] Image is loaded in "aspect fit" mode, showing the whole image but not adjusting the size of the view, aka 'letterboxed' mode.
- [ ] When you drag on stars, it updates a bottom label with the number and description of the rating
- [ ] Submit button does not activate unless both star ratings are picked
- [ ] On submit, spinner is shown until image loads
  - [ ] Kudos Earned and Images Rated updates properly (usually +13 and +1 respectively)

## You View
- [ ] Tapping in the API Key field should allow you to clear and paste or type in your API key
- [ ] Tapping "Done" on the keyboard or navigating away should save your API key
