Here we will explain how to save and load your captured pointcloud.

## Save pointclouds
Ok, you just captured the pointcloud and want to save it. The pointclouds uses PCD binary (part of [PCL - point cloud library](https://pointclouds.org/) tools) format. It is suitable to interact with different software and easily convert the formats. H3DS uses compression for PCD files by default, which you can disable in Settings.

1. Open the list of the captured pointclouds:
[[doc/list_of_not_active_point_clouds.png|alt=List of not active point clouds]]
2. Select the pointclouds you want to save (only the selected pointclouds will be saved):
[[doc/list_selected_point_cloud.png|alt=List with selected point cloud]]
3. Tap on the "floppy disc" icon to start the saving process:
[[doc/save_pointclouds_menu_button.png|alt=Tap on save pointclouds button]]
4. Now the system ask you about where to save your visible pointclouds:
[[doc/select_directory_to_save_screen.png|alt=Select directory to save dialog]]
5. Navigate to the required directory and click "Select" button
[[doc/choose_directory_to_save_screen.png|alt=Choose directory to save dialog]]
6. *Done* - now your selected pointclouds are saved in the directory you selected

## Load pointcloud
Now the opposite operation - you want to open the saved pointcloud.

1. Tap on the "opened directory" icon
[[doc/open_pointclouds_menu_button.png|alt=Tap on load pointclouds button]]
2. System will show the select file screen - you need to navigate and select the file
[[doc/select_file_to_load_screen.png|alt=Select directory to load dialog]]
3. Open the list of the captured pointclouds:
[[doc/list_of_not_active_point_clouds.png|alt=List of not active point clouds]]
4. Select the pointcloud you just opened:
[[doc/list_selected_point_cloud.png|alt=List with selected point cloud]]
5. *Done* - now you can see your captured pointcloud

## Export the scene
In `v0.4.0` we added support to export the 3d scene. It stores the current visible meshes & camera position into the binary glTF 2.0 `glb` format (using [Draco](https://google.github.io/draco/) compression by default, but could be disabled in settings).

> *WARNING*: this format is only for export and couldn't be imported right now. Also be careful - it could loss the data about the captured pointcloud (for example if you will set some custom compression settings), so be careful.

How to use it:
1. Open/Capture your pointclouds and select the ones you want to save:
[[doc/two_selected_pointclouds_edit_tab.png|alt=Two selected pointclouds]]
2. Click on the glTF2 export button
[[doc/export_scene_to_glb.png|alt=Exporting scene to glTF 2.0 format]]
3. Select directory, choose some name for the `glb` file and click `Save` button
[[doc/select_glb_file_to_export.png|alt=Select directory & glb file name]]
4. It will take some time to export & compress the scene (depends on the number of pointclouds & compression settings).
5. *Done* - your glb file is ready.

Also please check `Save.glTF2` settings section - you can disable compression: some software still don't support [Draco glTF 2 extension](https://github.com/KhronosGroup/glTF/tree/master/extensions/2.0/Khronos/KHR_draco_mesh_compression). Latest version (since ~v2.92) of Blender already can load Draco-compressed gltf2, so no worries about that.