# QA Testing List

This page is just a central location where I can keep track of QA tasks that need to be done before releases. Most of this will be features that need to be tested and checked for bugs.

***

### Map Interaction and Usage

- Map Movement
  - Panning with WASD
  - Panning with mouse wheel
  - Panning with right mouse button
  - Rotate camera with both mouse buttons together
- Object Display
  - Points that are hidden are not rendered
  - Vectors that are hidden are not rendered
  - Points that are set to auto-scale retain their visual size regardless of how far the camera is from the point
- Object Interaction
  - Double-clicking an object focuses your camera on it
  - Hovering over a point, vector, or moon/planet displays hover-text with the name of the object and relevant coordinate
  - Hovering over a point displays the hover-line and hover-circle, snapped to the point
  - Hovering over a vector displays the hover-line and hover-circle, snapped to the vector
  - Left-clicking a point opens the InfoWidget with the correct info
  - Left-clicking a moon/planet opens the InfoWidget with the correct info
- Context Menu
  - Right-clicking in empty space lets you:
    - View the origin point
    - Show all points, as in un-hide them
    - Reset default points, which triggers a confirmation modal
  - Right-clicking a point lets you:
    - View the point
    - Copy the point's coordinate to clipboard
    - Edit the point, which opens the WaypointManagementWidget + WaypointCRUDWidget
    - Hide the point
    - Delete the point, which triggers a confirmation modal
  - Right-clicking a vector lets you:
    - Copy the coordinate on the vector at the cursor's location
    - Edit the vector, which opens the VectorManagementWidget + VectorCRUDWidget
    - Delete the vector, which triggers a confirmation modal
  - Right-clicking a moon/planet lets you:
    - View the object
    - Copy the object's coordinate to clipboard
    - View the object's belt information if the moon/planet has a belt, which opens the InfoWidget in belt info mode
- Bottom Controls
  - The Eos SafeZone checkbox toggles the Eos SafeZone + the intersection ring
  - The Eox Zones checkbox toggles the Eos belt zones + intersection rings
  - The Grid checkbox toggles the circular grid and plane
  - Dragging the Pan Speed dragbar lets users adjust the panning speed
    - Works for both WASD, mouse wheel, and right-click panning
  - Clicking the refresh-panning-speed button resets the panning speed to 100
    - This button has a tooltip label

### Left Nav
- Waypoints, Vectors, Save Data, and Import Waypoints, and Coord Conversion buttons all toggle their respective widgets
- Only one right-aligned widget can be open at a time, auto-closing others if the user switches
- The buttons reflect which widget is currently open
- Save Data does not open a widget on web, but does on Electron
- Controls button opens the controls widget, displaying interaction controls
- Reload button triggers a full page reload
- Custom edge styling works correctly as the page is vertically resized
- Discord button opens an invite link to the discord server in a new tab
- Github button opens the github repository in a new tab
- Hovering the About button displays the about tooltip

### Waypoint Management Widget

- Widget can be closed via the X button
- Create Waypoint opens the WaypointCRUDWidget in create mode
- Reset Default Points triggers a confirmation modal before resetting the default points
- Data Table
  - The data table displays the name, coordinate, and actions for each point
  - The points are grouped by group
  - Groups can be expanded and collapsed
  - Rows have a hover state
  - Each row has the following actions:
    - Edit = opens the WaypointCRUDWidget in edit mode with the correct information
    - View = views the point in the map
    - Hide/Show = hides or shows the point on the map
    - Delete = triggers a confirmation popup before deleting the point

### Waypoint CRUD Widget
- Widget opens in 'create' or 'edit' mode as needed
- If in 'edit' mode, widget has the correct information populated in all fields
- Inputs
  - Can select an icon from the dropdown
  - Can type in a name. Required
  - Can type in a group. Required
  - Can select a color via the color picker. Defaults to red
  - Can type in an X coordinate. Must be a number. Required
  - Can type in a Y coordinate. Must be a number. Required
  - Can type in a Z coordinate. Must be a number. Required
  - Can toggle the Auto-Scale option
  - Can click Paste Coord to paste the coordinate in their clipboard into the form
  - Can flip between IPS and ISAN modes
    - IPS mode is the default and works as defined above
    - ISAN mode displays three more disabled inputs that are labeled as IPS converted coordinates
    - In ISAN mode, changes to the standard XYZ inputs automatically convert to IPS coordinates
  - Can click the Description dropdown to display the description input and preview panels
  - Can edit the description field and the preview updates as parsed markdown correctly
- Create button is disabled until all required fields are filled
- Clicking Create button creates the point and closes the widget. New point shows up in WaypointManagementWidget table
- Clicking cancel closes and resets the widget

### Vector Management Widget

- Widget can be closed via the X button
- Create Vector opens the VectorCRUDWidget in create mode
- Data Table
  - The data table displays the name, origin, direction, length, and actions for each vector
  - Rows have a hover state
  - Each row has the following actions:
    - Edit = opens the VectorCRUDWidget in edit mode with the correct information
    - Hide/Show = hides or shows the vector on the map
    - Delete = triggers a confirmation popup before deleting the vector

### Vector CRUD Widget

- Widget opens in 'create' or 'edit' mode as needed
- If in 'edit' mode, widget has the correct information populated in all fields
- Inputs
  - Can select a color via the color picker. Defaults to red
  - Can type in a name. Required
  - Can click Paste buttons under any coordinate input columns to paste clipboard into form
- User can flip between ODL and OE modes
  - Switch has a tooltip explaining the two modes to users
  - ODL Mode
    - Can type in a Length. Must be a number. Required
    - Can type in an origin point X coordinate. Must be a number. Required
    - Can type in an origin point Y coordinate. Must be a number. Required
    - Can type in an origin point Z coordinate. Must be a number. Required
    - Can type in a direction X component. Must be a number. Required
    - Can type in a direction Z component. Must be a number. Required
    - Can type in a direction Y component. Must be a number. Required
    - End Point fields are disabled
    - End Point fields are automatically calculated and populated as information is entered
  - OE Mode
    - Can type in an origin point X coordinate. Must be a number. Required
    - Can type in an origin point Y coordinate. Must be a number. Required
    - Can type in an origin point Z coordinate. Must be a number. Required
    - Can type in an end point X coordinate. Must be a number. Required
    - Can type in an end point Y coordinate. Must be a number. Required
    - Can type in an end point Z coordinate. Must be a number. Required
    - Length is disabled
    - Direction fields are disabled
    - Length and Direction are automatically calculated and populated as information is entered
- Create button is disabled until all required fields are set
- Clicking Create button creates the vector. New vector can be seen in the VectorManagementWidget table
- Clicking Cancel closes the widget

### Save Data Widget

- On Electron, this widget opens when the user clicks Save Data on the Left Nav
- Widget can be closed via the X button
- Can flip between the two saving options
- If custom is selected, can click Choose File Path button to open a system dialog to select a file path
- Clicking Save saves the map data as JSON data to the target file

### Import Widget

- Widget can be closed via the X button
- Can click Select JSON File to open a system dialog to select a JSON file
- Label of Select JSON File button changes to reflect the file name once a file is selected
- Clicking Load Data reads the JSON file and populates the table with information
  - Name, Coordinate, and Group are displayed for each point
  - Can select what points to import via checkboxes
- User can switch between Skip and Replace merging modes
- Switch has a tooltip that explains the two modes
- Clicking Import triggers a confirmation popup before merging the points into the system

### Coordinate Conversion Widget

- Widget opens at the top left of the page
- Widget has instructions about copy/paste format
- Widget has 2 input columns
  - Can select a coordinate grid for conversion from the dropdown
  - Can input XYZ coordinates
  - On change, the other input column is automatically updated with converted coordinates
  - Can click the open-external button to open a new tab to the currently selected grid's information page
  - Can click Clear button to reset inputs to 0,0,0
  - Can click Paste button to paste clipboard into inputs
  - Can click Copy button to copy inputs into clipboard

### Controls Widget

- Controls widget is positioned correctly on the left side of the screen
- Text can be selected, but otherwise the widget consumes no pointer actions
- Widget remains positioned correctly as page is resized
- Widget contains correct control information

### Info Widget

- Widget can be closed via the X button
- Information updates live as user clicks on objects in the map
- Object icon, name, type, and coordinate are all displayed correctly
- For points, the following actions are available:
  - View = view the point
  - Copy Coord = copies the coordinate to clipboard
  - Edit = opens the WaypointManagementWidget + WaypointCRUDWidget in edit mode with correct information
  - Delete = triggers a confirmation popup before deleting the point and closing the InfoWidget
- For moons/planets, the following actions are available:
  - View = view the planet/moon
  - Copy Coord = copies the coordinate to clipboard
  - View Belt Info = only available on objects that have a belt. Flips the InfoWidget to display belt information
- When the widget is displaying belt information, the View Belt Info button is changed to a View Description button
- Belt information is formatted and readable
- If there is no belt information, an empty state message is displayed

### Old Data Dialog

- When an old data structure has been identified, the OldDataDialog is shown and app initialization is halted
- Information about the old data structure update is displayed
- If the app is Electron, a file path selector is visible and usable
- Save/Backup Current Data button saves the currently outdated data to the target file or downloads a JSON from the browser
- Update Data To New Structure button correctly migrates existing old data to the new structure
- App does a full reload after migration is complete