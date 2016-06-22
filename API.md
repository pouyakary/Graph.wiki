[![min-header](https://cloud.githubusercontent.com/assets/2157285/16268271/f9205b04-38a2-11e6-805b-6d24efba06bc.jpg)](https://github.com/karyfoundation/graph/wiki)

# Welcome
Graph provides a real-time interactive notebook as well as a plugin system which you can use to program and automate graphs, create special renderings, do scientific analysis or as a hobby to explore the world of graphs _(have fun :grin:)_.
Because Graph is based on JavaScript, you can use all the power of JavaScript to write plugins or commands in the notebook.

#### Note
The API introduced in this article is based on an abstraction layer which normalizes the underlying core to be a natural high level abstraction. All the core tools offered by Graph are available under the `KaryGraph` namespace. Using the core system commands is harmful and may cause damage :scream:. However, due to the implementation design they are inevitable. Unless you're contributing to the core, we ask you not to use anything within that namespace. The available API is simple, very dynamic and safe in error handling as well as very optimized. By not using the API, you will end up having a same functioning API with different design and functions which causes compatibility issues across the community. In short, simply do not use any of the `KaryGraph` namespace tools in your plugins and notebooks.

# API

## Environment

### Graph

#### Reset
Removes all dots and resets the environment
```TypeScript
reset( ): void
```

### Notebook

#### Clear Screen
Cleans the notebook screen
```TypeScript
cls( ): void
```

#### Say
Prints whatever you want on the notebook screen
```TypeScript
say( input: any ): void
```


## Core API

### Dot

#### New Dot
Creates a dot and places it at a random position
```TypeScript
newdot( ): Dot

// stores the randomly generated dot
var dot = newdot( )
```

#### New Dots
Generates a given number of dots
```TypeScript
newdots( howManyDots: number ): Array<Dots>

// create an array of 5 new dots just added to the screen
let dots = newdots( 5 )
```

#### New Dot At
Creates a dot at the coordinates (x, y)
```TypeScript
newdotat( x: number, y: number ): Dot

// you can create a dot like....
var dot = newdotat( 50, 100 )
```

#### Get Dot
Returns a dot based on its number id
```TypeScript
getdot( id: number ): Dot

// gets the object of the dot with id 5
let dot = getdot( 5 )
```

#### Get Dots
Returns an array of dots based on an array of ids
```TypeScript
getdots( ...ids: Array<number> ): Array<Dot>

var a: Array<Dot> = getdots( 2, 5, 7 )
```

#### Count Dots
Returns the number of dots
```TypeScript
countdots( ): number
```

### Connections

#### Connect
Connects an array of dots in order
```TypeScript
connect( ...dotObjectOrId: Array<Dot|number> )

// this connects 1 to 2 and 2 to 3
let dot3 = getdot( 3 )
connect( 1, 2, dot3 )
```
<img width="275" alt="screen shot 2016-06-22 at 6 53 27 pm" src="https://cloud.githubusercontent.com/assets/2157285/16270511/cba8c2e8-38ab-11e6-947c-13a20ef1f78f.png">

#### Fan
Connects an array of dots like a fan
```TypeScript
fan( ...dotObjectOrId: Array<Dot|number> )

// this connects 1 to 2, 3 and 4
let dot3 = getdot( 3 )
fan( 1, 2, dot3, 4 )
```
<img width="275" alt="screen shot 2016-06-22 at 6 53 27 pm" src="https://cloud.githubusercontent.com/assets/2157285/16270511/cba8c2e8-38ab-11e6-947c-13a20ef178f.png">

#### Disconnect
Disconnects two dots from each other
```TypeScript
disconnect( dot1: number|Dot, dot2: number|Dot ): boolean

// you can use both dot id or dot object to disconnect each dot from
// each other assuming 1 and 2 are connected to each other.
var dot1 = getdot( 1 )
disconnect( dot1, 2 )
```

#### Has Edge
Checks if two dots are connected to each other
```TypeScript
hasEdge( dot1: number|Dot, dot2: number|Dot ): boolean

// returns true
newdots ( 2 )
connect ( 1, 2 )
var dot1 = getdot( 1 )
hasEdge ( dot1, 2 )
```

### Movements

#### Move
Moves a dot to coordinates (x, y)
```TypeScript
move( dot: number|Dot, x: number, y: number )

// move dot 1 to x=50, y=50
move( 1, 50, 50 )

// move dot 5 to x=20, y=100
let a = getdot( 5 )
move( a, 20, 100 )
```

#### Move To X
Moves a dot to the given x coordinate
```TypeScript
movex( dot: number|Dot, x: number )
```

#### Move To Y
Moves a dot to the given y coordinate
```TypeScript
movey( dot: number|Dot, y: number )
```

#### Move By X
Moves a dot by the given x coordinate
```TypeScript
movebx( dot: number|Dot, x: number )
```

#### Move By Y
Moves a dot by the given y coordinate
```TypeScript
moveby( dot: number|Dot, y: number )
```


## Math

### Matrices

#### Matrix
Returns the [adjacency matrix](https://en.wikipedia.org/wiki/Adjacency_matrix) of the graph
```TypeScript
matrix( ): number[][]
```

#### Graph From Matrix
Creates the graph represented by an [adjacency matrix](https://en.wikipedia.org/wiki/Adjacency_matrix)
```TypeScript
graphfrommatrix( matrix: number[][] )
```

### Properties

#### Order
Returns the [order](https://en.wikipedia.org/wiki/Glossary_of_graph_theory#order) of the graph
```TypeScript
order( ): number
```

#### Size
Returns the [size](https://en.wikipedia.org/wiki/Glossary_of_graph_theory#size) of the graph
```TypeScript
size( ): number
```

#### Degree
Returns the [degree](https://en.wikipedia.org/wiki/Degree_(graph_theory)) of a vertex
```TypeScript
degree( vertex: number|Dot ): number
```

#### Neighbors
Checks if two dots are [neighbors](https://en.wikipedia.org/wiki/Glossary_of_graph_theory#neighbour)
```TypeScript
neighbors( dot1: number|Dot, dot2: number|Dot ): boolean
```

#### Get Neighborhood
Returns the [neighborhood](https://en.wikipedia.org/wiki/Neighbourhood_(graph_theory)) of a dot
```TypeScript
neighborhood( dot: number|Dot ): Array<Dot>
```

#### Eulerian Path
Checks if graph is an [Eulerian Path](https://en.wikipedia.org/wiki/Eulerian_path)
```TypeScript
eulerianpath( ): boolean
```

#### Eulerian Cycle
Checks if graph is an [Eulerian Cycle](https://en.wikipedia.org/wiki/Glossary_of_graph_theory#Eulerian)
```TypeScript
euleriancycle( ): boolean
```


## Rendering

### Sorting

#### Tree
Rearranges the (tree-based) graph to a tree
```TypeScript
sort( )
```
<img width="275" alt="screen shot 2016-06-22 at 6 53 27 pm" src="https://cloud.githubusercontent.com/assets/2157285/16270511/cba8c2e8-38ab-11e6-947c-13a20ef78f.png">
