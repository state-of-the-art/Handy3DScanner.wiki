Since v0.4.0 Edit tab supports 2 pointcloud display modes - `POINTS` & `TRIANGLES`:
* POINTS mode - show all the not invalid points.
* TRIANGLES mode - displaying an automatically generated mesh for the pointcloud. It will not show the points that not connected to any triangle.

## Points invalidation
Invalid - points with `Z` (depth) less then 0.01 and more than 10.0.
* Points with Z < 0.01 is just impossible with the current cameras (Z with value 0.0 means point is placed right in the camera). So it's quite safe to remove such points.
* Points with Z > 10.0 is too far from camera to get somehow useful depth values.

[[doc/stereo_camera_invalid_points.png|alt=Schema of the points invalidation]]

Both this min & max values will be configurable: [#52](../issues/52).

## Triangulation
For now algorithm is quite simple: we have a rectangular grid of points (that we got from processing of 2 pictures from left and right camera) with known height & width. So we going through the rows of the points and creating connection with the next points around. For example for 3x3 point grid it will create the next triangles:

[[doc/3x3_grid_triangulation_example.png|alt=Simple algorithm of filling the 3x3 grid of points]]
1. (`1,1` `2,1` `1,2`
2. `1,2` `2,1` `2,2`)
3. (`1,2` `2,2` `1,3`
4. `1,3` `2,2` `2,3`)
5. ...

This algorithm is not 100% accurate - we missing some surfaces in the corners, but overall it's quite quick and works for us right now.

## Switch between the modes
It's quite easy:
1. Open/Capture some pointcloud and open it in the Edit tab:
[[doc/edit_switch_edit_mode_points.png|alt=Pointcloud in POINTS mode]]
2. Tap/Click on the marked with red arrow `mode box` - and it will switch to `TRIANGLES` mode:
[[doc/edit_switch_edit_mode_triangles.png|alt=Pointcloud in TRIANGLES mode]]
3. Tap/Click on it again to switch back to `POINTS` mode.