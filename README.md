# Campus Map Finder: ReadMe

DATSTAL_E41 Term Project - Group 10

Git repository: https://github.com/VinceEmperado/DATSTAL-E41-TermProject

A text-only Java program that finds a path between two places on the De La
Salle University (DLSU) Manila campus. The campus is stored as a graph, and
Breadth-First Search (BFS) finds the path with the fewest stops.


## Files

| File            | What it is                                            |
|-----------------|-------------------------------------------------------|
| CampusMain.java | Main menu with the 4 choices (program starts here)    |
| Campus.java     | Reads map.txt and builds the graph                    |
| Graph.java      | Undirected graph of places and roads, and BFS         |
| PlaceList.java  | Growable array of place names, sort and linear search |
| IntQueue.java   | Circular array queue used by BFS                      |
| map.txt         | The campus map (29 places, 49 roads)                  |


## How to compile and run

### 1. Through Terminal

You need the Java JDK (version 17 or newer). Open a terminal in the project
folder (the folder that contains `src`), then type:

1. Compile:

   ```
   javac -d out src/CampusMain.java src/Campus.java src/Graph.java src/PlaceList.java src/IntQueue.java
   ```

2. Run:

   ```
   java -cp out CampusMain
   ```

Run the program from the project folder, not from inside `src`, so it can find
the default map file at `src/map.txt`.

### 2. Through IntelliJ

To run it in IntelliJ IDEA, open the project folder, right-click
`CampusMain.java` and choose **Run 'CampusMain.main()'**.


## How to use

The main menu shows four choices:

```
1. Load the map file
2. Show all places
3. Find path between two places
4. Quit
```

1. Choose **1** first, then press Enter to load `src/map.txt` (or type the name
   of another map file).
2. Choose **2** to list all places from A to Z.
3. Choose **3**, then type the starting place and the destination. Spaces are
   allowed, and upper or lower case does not matter (for example:
   `henry sy hall`).
4. Choose **4** to quit.

Example:

```
From: Taft Avenue LRT
To: Amphitheater
Path: Taft Avenue LRT -> Taft Gate -> La Salle Hall -> Marian Quadrangle -> Amphitheater
Number of stops: 4
```


## Map File Format

Each line is one two-way road written as two place names separated by a space.
Spaces inside a name are written as underscores:

```
Henry_Sy_Hall La_Salle_Hall
Taft_Gate Taft_Avenue_LRT
```


## Who wrote each part

| Part                                                       | Written by                                                                     |
|------------------------------------------------------------|--------------------------------------------------------------------------------|
| CampusMain.java (main menu and error messages)             | Paragas, Nash Breann C.                                                        |
| Campus.java (reads map.txt and builds the graph)           | Emperado, Vince Delphine C.                                                    |
| Graph.java (graph and BFS)                                 | Paragas, Nash Breann C.; Emperado, Vince Delphine C.; Tiu, Matthew Gabriel S. |
| IntQueue.java (queue used by BFS)                          | Paragas, Nash Breann C.; Emperado, Vince Delphine C.                          |
| PlaceList.java (array/list, insertion sort, linear search) | Paragas, Nash Breann C.; Tiu, Matthew Gabriel S.                              |
| map.txt (campus map)                                       | Emperado, Vince Delphine C.; Tiu, Matthew Gabriel S.                          |
