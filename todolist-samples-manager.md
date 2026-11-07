_With our sample manager any user should be able to..._

## Part I: Have a persistant sample manager

* [x] Read the global stockage and free space.
* [x] Wait the initial GET with a loader.
* [x] Access to the `samplegroup` list.
* [x] Open/close a the `samplegroup`.
* [x] Open/close all the `samplegroup`s at once.
* [x] Create a new `samplegroup`.
* [x] Rename a `samplegroup`.
* [x] Delete an empty `samplegroup`.
* [x] Delete a non-empty `samplegroup` after a confirmation.
* [x] Reorder a `samplegroup`s.
* [x] Read the size of each `samplegroup` and how many sample are in it.
* [x] Read the format and size of each `sample`.
* [x] Read the duration of each `sample`.
* [x] Upload a `sample` to a `samplegroup`.
* [x] Delete a `sample` from a `samplegroup`.
* [x] Download a `sample`.
* [x] Rename a `sample`.
* [x] Have a waveform visual for every `sample`.
* [x] Rename by dblclicking on names.
* [x] Refresh all the data.
* [x] Play/pause/stop a `sample` with buttons.
* [x] Play/pause the focused `sample` with the Space key.
* [x] Pause the playing `sample` with the Space key even without focus.
* [x] Change the currentTime of a `sample`.
* [x] Reorder the `sample`s.
* [x] Change a `sample` parent group.
* [x] Have a stockage limit.
* [x] Have an error if after uploading a same sample twice.
* [x] Upload mono sample.

## Part II: Have nice finitions

* [x] Have all the options inside a dropdown menu.
* [x] Convert an existing WAV `sample` into MP3.
* [x] Clone a WAV `sample` into MP3.
* [x] Have a cute progressbar for the stockage display.
* [ ] Have some explanations when not connected.
* [ ] Change the volume output.
* [ ] Scroll into view and see the `sample` flashing just after the upload.
* [x] Upload multiple `sample`s to a `samplegroup` at the same time.
* [ ] Drop `sample`s to a `samplegroup` from outside.
* [ ] See which `sample` is used in which `composition`.
* [ ] Confirm before deleting a used `sample`.

## Part III: Connect it to the DAW

* [x] List the `sample`s in the DAW's "cloud" `library`.
* [x] Use a `sample` as a `pattern` in a composition, save it and retrieve it.
* [ ] Replace a `pattern`'s buffer with any other `sample`.
* [ ] See a warning message after opening a composition containing old style `pattern-buffer`.
* [ ] After saving a `composition`, upload the `sample`s used into a `samplegroup`.

## Part IV: Edit buffers

* [x] Zoom in the buffer to see everything.
* [x] Have a minimap showing the view.
* [x] Resize the minimap's view to zoom.
* [x] Have a fullscreen button.
* [x] Cut the selected audio away.
* [x] Silent the selected audio.
* [x] Reverse the selected audio.
* [x] Save the `sample` changes in the its format.
* [x] Extract the selected audio into a new `sample`.
* [x] Play in loop the selection.
