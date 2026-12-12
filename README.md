# Campus Map Finder

Datstal Final - Project Group 5 (E40) - Java

Group Members

1. Balinagay, Harold Jay E.
2. Cruz, Kyle Timothy V.
3. Troncales, Tommi Roi C.

Campus Map Finder is a console program that finds the route with the fewest stops between two buildings on campus. It reads the campus map from a text file, stores it as a graph, and uses breadth-first search (BFS) to find the shortest path.

What the Program Does

The program shows a four-option menu:

1. Load the map file, then print every place and the places it connects to 

2. Show all places in A-to-Z order 

3. Find a path between two places and print the route and number of stops 

4. Quit 

Options 2 and 3 need the map to be loaded first. If it is not, the program says "Load the map file first."

 Requirements

- Java 25 or newer
- Run the program from the "project root folder", because the map file is opened with the relative path `src/com/DatstalFinalProjectGroup5E40/resources/map.txt`

 How to Run

IntelliJ IDEA: open the project and run `Main`.

## How to Run (Command Prompt)

### Requirements
- JDK 26 (the project uses `IO.print` / `IO.println`)

### 1. Open the project folder
Open CMD in the project root, the folder that contains `src`:

```
cd path\to\Datstal-Final-Project
```

### 2. Compile

```
mkdir out
javac -d out src\com\DatstalFinalProjectGroup5E40\Main.java src\com\DatstalFinalProjectGroup5E40\datastructure\*.java src\com\DatstalFinalProjectGroup5E40\algorithms\*.java
```

### 3. Run

```
java -cp out com.DatstalFinalProjectGroup5E40.Main
```

Sample Run

```
CAMPUS MAP FINDER
1. Load the map file
2. Show all places in A-to-Z order
3. Find a path between 2 places
4. Quit
Choose (1-4): 3
Enter starting place: Botanical_Garden
Enter destination place: Br._Andrew_Building

Path Found:
Path: Botanical_Garden -> St._La_Salle_Hall -> Velasco_Hall -> Gokongwei_Hall -> Br._Andrew_Building
Number of stops: 4
```

Names are written with underscores exactly as shown in option 2 for example `Br._Andrew_Building` and `St_Joseph_Building`. Capital letters do not matter, but spaces in place of underscores are not accepted. Use option 2 to copy the exact names.

Map File Format

`map.txt` has one road per line: two place names separated by a space. Roads work in both directions as the graph is undirected. The map has 15 places and 22 roads.

```
St._La_Salle_Hall Br._Connon_Hall
St._La_Salle_Hall Botanical_Garden
```

Project Structure

```
com.DatstalFinalProjectGroup5E40
├── Main.java                  Menu and program loop
├── datastructure
│   ├── Graph.java             Map stored as an adjacency matrix; loads map.txt
│   ├── Queue.java             Circular array queue of place indices (used by BFS)
│   └── Array.java             Array-based list class (size, isEmpty, isFull)
└── algorithms
    ├── BFS.java               Shortest path (fewest stops) between two places
    ├── InsertionSort.java     Sorts place names A-to-Z, ignoring case
    └── LinearSearch.java      Finds a place name in a String array, ignoring case
```

 How It Works

1.  `Graph.loadFromFile` reads each line, adds both places, and marks the road in both directions in the matrix.
2.  The place names are copied into a new array and sorted with insertion sort, so the graph's own index order is never changed.
3.  `BFS.findPath` looks up both place indices, then explores outward from the start using the queue. It records each place's parent as it goes. When it reaches the destination, it follows the parents back to the start and prints the path in reverse, with stops equal to the number of roads traveled.

 Error Handling

- Missing map file: "Error: file not found"
- Empty map file or no valid roads: "Error: Map file is empty or contains no valid roads."
- Choosing option 2 or 3 before loading: "Load the map file first."
- Blank start or destination: error message, back to the menu
- Misspelled or unknown place: "Error: Place name is wrong. Please check your spelling."
- Start equals destination: "You are already at ... Stops: 0"
- No route between two places: "Error: There is no path between ... and ..."
- Menu input other than 1 to 4: "Invalid choice. Enter a number from 1 to 4."
- Queue overflow or underflow: prints a message and returns safely

Member Contributions

Balinagay - Graph Data Structure, Main Menu, Project Structure, File reader

Cruz - Error handling, Queue Data Structure, BFS Algorithm

Troncales - Array Data Structure, Linear Search and Insertion Sort Algorithm
