This page is about where we are with supporting different phones ([devices info](Test-Devices)).

## Notes
* *ASUS ZenFone 2 Laser* - Processor is the bottleneck, disabling `Camera.Streams.Depth` filters helping to get 6fps
* *Lenovo Phab 2 Pro Tango* - Worse one to use with d400 cameras. Very unstable USB2 connection and limited power output don't allow to be sure: will camera connect or not... [#35](../issues/35)
* *Motorola Moto Z2 Play* - Processor is the bottleneck, disabling `Camera.Streams.Depth` filters helping to get ~11fps

## Version 0.5.2

|        Device           |    OS     | USB | Start | D415  | D435i | FPS | ARCore | Edit | Save | Load | Export |
| ----------------------- | --------- | --- | :---: | :---: | :---: | :-: | :----: | :--: | :--: | :--: | :----: |
| ASUS ZenFone 2 Laser    | Android 5 | 2.0 | ? | ? | ? | ? | ? | ? | ? | ? | ? |
| Lenovo Phab 2 Pro Tango | Android 6 | 2.0 | ? | ? | ? | ? | ? | ? | ? | ? | ? |
| ASUS ZenFone AR         | Android 7 | 2.0 | ? | ? | ? | ? | ? | ? | ? | ? | ? |
| Samsung Galaxy S8 *root | Android 7 | 3.1 | ? | ? | ? | ? | ? | ? | ? | ? | ? |
| Motorola Moto Z2 Play   | Android 8 | 3.1 | ? | ? | ? | ? | ? | ? | ? | ? | ? |
| Xiaomi Redmi Note 6 Pro | Android 8 | 2.0 | ? | ? | ? | ? | ? | ? | ? | ? | ? |
| Google Pixel            | Android 9 | 3.0 | ? | ? | ? | ? | ? | ? | ? | ? | ? |
| Samsung Galaxy S10 *root | Android 10 | 3.1 | O | O | ? | 15.3 | O | O | O | O | O |

## Version 0.4.0

|        Device           |    OS     | USB | Start | D415  | D435i | FPS | Edit | Save | Load | Export |
| ----------------------- | --------- | --- | :---: | :---: | :---: | :-: | :--: | :--: | :--: | :----: |
| ASUS ZenFone 2 Laser    | Android 5 | 2.0 | O | O | O | 1.4 | O | O | O | O |
| Lenovo Phab 2 Pro Tango | Android 6 | 2.0 | O | C | X | 1 | O | O | O | O |
| ASUS ZenFone AR         | Android 7 | 2.0 | O | O | O | 6 | O | O | O | O |
| Samsung Galaxy S8 *root | Android 7 | 3.1 | O | O | O | 14 | O | O | O | O |
| Motorola Moto Z2 Play   | Android 8 | 3.1 | O | O | O | 3.5 | O | O | O | O |
| Xiaomi Redmi Note 6 Pro | Android 8 | 2.0 | O | O | O | 6 | O | O | O | O |
| Google Pixel            | Android 9 | 3.0 | O | O | O | 10 | O | O | O | O |

## Version 0.2.2

|        Device           |    OS     | USB | Start | D415  | D435i | FPS | View | Edit | Save | Load |
| ----------------------- | --------- | --- | :---: | :---: | :---: | :-: | :--: | :--: | :--: | :--: |
| ASUS ZenFone 2 Laser    | Android 5 | 2.0 | O | O [#31](../issues/31) | O | 1-3 | O | O | O | O |
| Lenovo Phab 2 Pro Tango | Android 6 | 2.0 | O | D [#35](../issues/35) | D [#35](../issues/35) | 0.2-1 | O | O | O | O |
| ASUS ZenFone AR         | Android 7 | 2.0 | O | O | O | 5-6 | O | O | O | O |
| Samsung Galaxy S8 *root | Android 7 | 3.1 | O | O | O | 30 | O | O | O | O |
| Xiaomi Redmi Note 6 Pro | Android 8 | 2.0 | O | O | O | 5-6 | O | O | O | O |
| Google Pixel            | Android 9 | 3.0 | O | O | O | 15-20 | O | O | O | O |

## Legend
All the tests are performed over default settings

* Start - application is starting and showing the interface, allow interaction with available buttons
* USB - best USB connection
* D415/D435i - camera detected & providing the default stream picture and could capture the pointclouds [#22](../issues/22)
* FPS - frames per second with a good surface on the best USB connection (filters & processing by default)
* Edit - captured pointcloud could be selected/rotated on the Edit tab with POINTS/TRIANGLES mode
* Save - active pointcloud could be saved to the selected directory
* Load - pointcloud could be loaded from the selected file
* Export - scene could be exported as glTF2 glb file

Values:
* O: Test passed (could have minor issues)
* X: Test failed
* ?: Not tested
* C: Camera working, but without the color stream
* D: Camera detected, but not working properly