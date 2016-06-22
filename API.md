[![min-header](https://cloud.githubusercontent.com/assets/2157285/16268271/f9205b04-38a2-11e6-805b-6d24efba06bc.jpg)](https://github.com/karyfoundation/graph/wiki)

# Welcome
Graph gives you a real-time interactive notebook as well as a plugin system, so that you can program and automate graphs, create special renderings, use graph for scientifical analysis or even use it for hobby and to explore the world of graphs. 
As Graph runs on JavaScript, you have all the power of JavaScript to write your plugins or writing commands in the notebook.

#### Note
The core of the Graph works very differently that how it behaves. The API introduced in this article is based on an abstraction layer that normalizes the underlying core to be a natural high level abstraction. All the core tools of the Graph are available under the `KaryGraph` namespace. Using the functionality provided by the core system commands is dangerous and may cause damage however because of the implementation design they are unavoidable. Unless you're contributing to the core we ask you not to use anything within that namespace. API that is provided to you is simple, very dynamic, and safe in error handling and very optimized. By not using the API you will end up having a same functioning API but with different design and functions and it will create compatibility problems across the community. So we dearly ask you not to use any of the `KaryGraph` namespace tools in your plugins and notebooks. 

# API 

## Environment

### Graph

#### Reset
Removes all the dots and resets the whole environment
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
Prints what ever you want on the notebook screen
```TypeScript
say( input: any ): void
```


## Core API

### Dot

#### New Dot
This function creates a dot and places it at a random coordinate. 
```TypeScript
newdot( ): Dot

// generates a dot at some random coordinates
var dot = newdot( )
```

#### New Dots
This function generates a specified number of dots by iterating over the `newdot( )` function.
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
This function gets a dot based on it's number id.
```TypeScript
getdot( id: number ): Dot

// gets the dot object for dot with id 5
let dot = getdot( 5 )
```

#### Get Dots
Gets an array of dots based on the array of ids 
```TypeScript
getdots( ...ids: Array<number> ): Array<Dot>

var a: Array<Dot> = getdots( 2, 5, 7 )
```

### Connections

#### Connect
Connects an array of dots in order
```TypeScript
connect( ...dotOrId: Array<Dot|number> )

// this connects 1 to 2 and 2 to 3
let dot3 = getdot( 3 )
connect( 1, 2, dot3 )
```
<img width="275" alt="screen shot 2016-06-22 at 6 53 27 pm" src="https://cloud.githubusercontent.com/assets/2157285/16270511/cba8c2e8-38ab-11e6-947c-13a20ef1f78f.png">

#### Disconnect
Disconnects two dots from each other.
```TypeScript
disconnect( dot1: number | Dot, dot2: number | Dot ): boolean

// you can use both dot id or dot object to disconnect each dot from
// each other assuming 1 and 2 are connected to each other.
var dot1 = getdot( 1 )
disconnect( dot1, 2 )
```

### Movements

#### Move
Lets you move a dot to coordinates (x, y)
```TypeScript
move( dot: number|Dot, x: number, y: number )

// moving dot 1 to x=50, y=50
move( 1, 50, 50 )

// moving dot 5 to x=20, y=100
let a = getdot( 5 )
move( a, 20, 100 )
```