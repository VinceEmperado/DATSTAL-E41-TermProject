# Campus Map Finder

DATSTAL_E41 Term Project - Group 5

A text-only Java program that finds a path between two places on the
De La Salle University (DLSU) Manila campus. The campus is stored as a
graph, and Breadth-First Search (BFS) finds the path with the fewest stops.

Git repository: https://github.com/VinceEmperado/DATSTAL-E41-TermProject


## Files

| File             | What it is                                            |
|------------------|-------------------------------------------------------|
| CampusMain.java  | Main menu with the 4 choices (program starts here)    |
| Campus.java      | Reads map.txt and builds the graph                    |
| Graph.java       | Undirected graph of places and roads, and BFS         |
| PlaceList.java   | Growable array of place names, sort and linear search |
| IntQueue.java    | Circular array queue used by BFS                      |
| map.txt          | The campus map (29 places, 49 roads)                  |


## How to compile and run

You need the Java JDK (version 17 or newer). Open a terminal in the
project folder (the folder that contains `src`), then type:

    javac -d out src/CampusMain.java src/Campus.java src/Graph.java src/PlaceList.java src/IntQueue.java
    java -cp out CampusMain

Run the program from the project folder, not from inside `src`, so it can
find the default map file at `src/map.txt`.

To run it in IntelliJ IDEA, open the project folder, right-click
`CampusMain.java` and choose **Run 'CampusMain.main()'**.


## How to use

    1. Load the map file
    2. Show all places
    3. Find path between two places
    4. Quit

1. Choose **1** first, then press Enter to load `src/map.txt`
   (or type the name of another map file).
2. Choose **2** to list all places from A to Z.
3. Choose **3**, then type the starting place and the destination.
   Spaces are allowed, and upper or lower case does not matter
   (for example: `henry sy hall`).
4. Choose **4** to quit.

Example:

    From: Taft Avenue LRT
    To: Amphitheater
    Path: Taft Avenue LRT -> Taft Gate -> La Salle Hall -> Marian Quadrangle -> Amphitheater
    Number of stops: 4


## Map file format

Each line is one two-way road written as two place names separated by a
space. Spaces inside a name are written as underscores:

    Henry_Sy_Hall La_Salle_Hall
    Taft_Gate Taft_Avenue_LRT


## Who wrote each part

| Student | Part                                                       |
|---------|------------------------------------------------------------|
| ___     | PlaceList.java (array/list, insertion sort, linear search) |
| ___     | IntQueue.java and BFS in Graph.findPath()                  |
| ___     | Graph.java and Campus.java (graph and file reader)         |
| ___     | CampusMain.java (main menu and error messages)             |
| ___     | map.txt (campus map)                                       |

All team members tested the program and wrote the report.
