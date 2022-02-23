# QA Testing Task List

This page is just a central location where I can keep track of QA tasks that need to be done before releases. Most of this will be features that need to be tested and checked for bugs.

***

### Map Interaction and Usage

- Map Movement
  - Panning with WASD
  - Panning with mouse wheel
  - Panning with right mouse button
  - Rotate camera with both mouse buttons together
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