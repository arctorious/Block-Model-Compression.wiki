# Coding Standards:

All loops iterating through 3D space should be structured with z, y, x nested loops, like so:

`for(int z = 0; z < Z_MAX; ++z) {`
    `for(int y = 0; y < Y_MAX; ++y) {`
        `for(int x = 0; x < X_MAX; ++x) {`
            `// Your code here`
        `}`
    `}`
`}`

Function Calls: When making function calls that involve coordinates, the arguments should be in the order x, y, z, followed by any additional parameters:

`functionName(x, y, z, additionalParam1, additionalParam2, ...);`

Camel case for class names, class variables and function names, snake case for file names. JSDoc commenting in header files and inline commenting in cpp files. 

E.g.
`class MyClass`
`{`
    `public:`
        `MyFunction(Param1, Param2, Param3);`

    `private:`
        `myAttribute1;`
        `myAttribute2;`
`};`