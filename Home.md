![image](https://cloud.githubusercontent.com/assets/2152766/5592097/17eca316-91ac-11e4-946f-aae6edbbb566.png)

| Requirement  | Description
|--------------|------------
| OS           | Windows, Linux or OSX
| Host         | Autodesk Maya 2013 +

### Man and Hand

This tutorial will illustrate how to two artists can work on separate assets that will eventually need to interact.

The goal is to facilitate work on assets that somehow interact but require work to be performed by different artists. It could be a character or environment prop that needs to fit or align with some other asset, or data passing through departments - such as geometry being converted into pixels or animation curves baking into points. Really any scenario in which multiple artist collaborate on a single result, as is often the case in film, games or commercials.

##### Implementation

We will be working with two assets in this tutorial.

1. An arm
2. A hand

The arm and hand will each provide for an interface towards each other; the arm ultimately acting as *parent* for the hand, governing it's overall motion. They will then be assembled together into a final scene,

### Working with the content

You can follow along with this tutorial in the comfort of your own computing environment. In this way, you can get hands-on practice of really writing Pyblish plug-ins and also on using the recommended tools.

The tutorial relies on the use of the Git versioning system for project files management. You don't need to know anything about Git to follow the tutorial other than how to install and run a few git commands.

#### Install Git

You can download and install Git from http://git-scm.com/download. Once installed you should have access to the git command line tool. The main commands that you will need to use are:

- `git clone   ` : clone a remote repository onto your local machine
- `git checkout` : check out a particular branch or a tagged version of the code to hack on

### Download Tutorial Content

Download the tutorial content by running the following command:

```bash
git clone https://github.com/pyblish/tutorial-1-man-and-hand.git
```

This command creates the `tutorial-1-man-with-hand` directory in your current directory.

#### [`Designing the interface ->`](Designing the interface)


