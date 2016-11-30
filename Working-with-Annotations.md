# Adding/ Editing Annotations

Once annotation and/or media files are loaded and displayed:

![](http://hcm-lab.de/projects/ssi/wp-content/uploads/2016/11/nova_edit_session.png)

Generally, all media (e.g. videos, but also other signal streams) are displayed in the upper half of the window. All annotation related data is displayed in the lower half of the window. Below the annotation tracks a slider bar is displayed, which allows you to move the displayed clip along the time scale. You can enlarge and shrink the clip by changing the size of the scroll button. If you double-click on the scroll button the whole session is shown (not recommended if you have a lot of labels in your annotation tracks, e.g. when a transcription on word level is loaded). Playback buttons are found on the bottom of the window. Also, you will see a red and a green marker. The red one marks the current playback position (it will move during playback or if you click on a signal track). The green one only moves if you click on an annotation track and helps you to align your labels with the signal tracks. 

## Free Annotation Tiers

To place a new segment right click on the start position of the label, keep button pressed and move the cursor to the end position (or vice-versa). Now release the button and a new segment will be added (and selected). If 'Force Label' is active you will be asked to enter label name and confidence. Otherwise it gets the label that was previously used. To edit an existing segment left click inside the segment (the color of the selected segment will change to blue). If you now move the cursor near the borders two arrows will be displayed and you can change the position by holding down the left mouse button. If you move the cursor towards the center of the segment you can move the whole segment along the track. To change the label hit the 'W' key. Note that you can change the position of a label during playback. If 'Follow Annotation' is active a newly added segment will be immediately played back. Alternatively, you can also jump to a segment by selecting it from the list left to the annotation tiers. It is also possible to select several segments in the list and rename them all at once.

## Discrete Annotation Tiers

Works in the same way as free annotations, but when entering or changing a label a selection dialogue pops up that allows you to select a name from the loaded scheme. Alternatively, you can change the label name of a selected segment by pressing a key between '0' and '9'. For example, if the selected scheme contains three names 'A','B' and 'C' pressing '1' assigns 'A', '2' assigns 'B', and '3' assigns 'C'. Any other numbers and '0' assign the garbage class.

## Continuous Annotation Tiers

To change the values in a continuous track hold down the right mouse button and move the cursor to the desired position within the track. You will notice that the values immediately start to follow the cursor. Hitting 'Ctrl' turns on the live annotation mode. Now a white button is displayed at the left border of the current track and only the value at the current playback position (red marker) will follow your vertical mouse movement (horizontal position of the mouse is ignored). It is no longer required to hold down the right mouse button. This is especially handy to annotate during playback. Hitting 'Ctrl' turns off the live annotation mode and brings back the default behavior.

![](http://hcm-lab.de/projects/ssi/wp-content/uploads/2016/11/nova-edit-continuous.png)
