Before devising a publishing workflow for this synchronisation, let's take a moment to consider what the requirements should be for these assets to pass through validation.

**Per asset, we need**

1. A common interface
2. A method of determining input and output

### Common Interface

![image](https://cloud.githubusercontent.com/assets/2152766/5592131/ae5761d6-91ae-11e4-9ab4-319731532e9b.png)

For an interface, let's decide that each asset must provide for attributes on it's top-level node - i.e. it's [`assembly`][assembly]. Every asset is guaranteed to have an assembly and is capable of storing the attributes we require.

### Input / Output

![image](https://cloud.githubusercontent.com/assets/2152766/5592135/da03df58-91ae-11e4-8f10-33e7bcc40da4.png)

As each asset will provide for complementing interfaces, we need some way of determining the **role** of each attribute that will allow us to programmatically determine with which attribute a neighbouring attribute can interface with.

![image](https://cloud.githubusercontent.com/assets/2152766/5595247/9cfd7d82-9265-11e4-8184-ee33587e08dd.png)

This will allow us to devise an arbitrary amount of outputs on one asset, and have a one-to-many relationship between it and other assets of either partially or fully matching interfaces.

![image](https://cloud.githubusercontent.com/assets/2152766/5592138/56332066-91af-11e4-8c60-1e452ce6f04a.png)

Before we move onto implementing these requirements, let's get you setup with the content for this tutorial.

#### [`Tutorial: Setup ->`](Tutorial%3A-Setup)

[assembly]: http://help.autodesk.com/cloudhelp/2015/ENU/Maya-Tech-Docs/CommandsPython/ls.html#flagassemblies