#### Code Quality Checks: 
The code that is being merged to main branch has passed code review, meets coding standards, and adheres to agreed-upon guidelines for maintainability and readability. Code has been reviewed and approved by peers. Code has been following group coding standards.


#### Integration and optimization: 
Changes made to the base classes for optimization purposes will still allow the rest of the codebase to function without errors. Any optimizations to be made that would break the code but provide promising results must be discussed with the rest of the development team before applying it to the main codebase.

#### Compilation testing: 
The compiled version of the code works on the Titan Windows machine and has been tested with the given Python testing script locally.

All loops iterating through 3D space should be structured with z, y, x nested loops, like so:
```
for(int z = 0; z < Z_MAX; z++)
{
    for(int y = 0; y < Y_MAX; y++)
    {
        for(int x = 0; x < X_MAX; x++)
        {
            //Your Code here
        }
    }
}
```

#### Function Calls: 
When making function calls that involve coordinates, the arguments should be in the order x, y, z, followed by any additional parameters:

`functionName(x, y, z, additionalParam1, additionalParam2, ...);`

Camel case for class names, class variables and function names, snake case for file names. JSDoc commenting in header files and inline commenting in cpp files. 

E.g.
```
class MyClass
{
    public:
        MyFunction(Param1, Param2, Param3);

    private:
        myAttribute1;
        myAttribute2;
};
```