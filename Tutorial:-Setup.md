You are now ready to get started with the tutorial content.

![image](https://cloud.githubusercontent.com/assets/2152766/5592743/5f2f5972-91d8-11e4-9418-6ee42b894643.png)

In this step, you will become familiar with some typical assets, learn how to initiate a publish with the default plug-ins and inspect the resulting output.

In the `tutorial-1-man-and-hand` directory, run this command:

```bash
git checkout -f step-0
```

This resets your workspace to step 0 of the tutorial, which is a skeleton directory layout and Maya launch wrapper. We will customise this wrapper next.

![image](https://cloud.githubusercontent.com/assets/2152766/5592756/ce470bd4-91d8-11e4-8e1e-34e0a797eb63.png)

### Installing Pyblish

To follow along with this tutorial, you will need to install Pyblish and it's integration for Maya. It is recommended to perform the following steps within a virtual environment.

1. Install Pyblish

 ```bash
$ virtualenv pyblish-tutorial --no-site-packages
$ pyblish-tutorial\Scripts\activate
(pyblish-tutorial) $ pip install pyblish-maya
```

2. Testing the installation

 ```bash
$ pyblish test
```

It should produce a number of messages, ending with `OK`.

### Wrapper

![image](https://cloud.githubusercontent.com/assets/2152766/5592763/41c1ebce-91d9-11e4-9d87-dae094661eaf.png)

The wrapper is a Python script that sets environment variables and runs Maya.

```python
MAYAPATH = r"c:\Program Files\Autodesk\Maya2013\bin\maya.exe"
PYBLISHINSTALLDIR = r"c:\Python27\lib\site-packages"
```

**Modify wrapper.py**

1. Open `wrapper.py` in your favourite text-editor
2. Modify `MAYAPATH` to point to your Maya executable
3. Modify `PYBLISHINSTALLDIR` to point to your virtual environment in which you installed Pyblish

Running the script should now bring you into Autodesk Maya and you'll notice two new items in your file-menu.

![image](https://cloud.githubusercontent.com/assets/2152766/5592747/8c02b70a-91d8-11e4-99e7-d4e39ae70bd0.png)

1. Publish
2. Validate

The `Publish` button will initiate a publish using the current configuration. We'll talk more about configuring publishes in a bit.

### Testing

If you press `Publish` you will notice some output in your Script Editor.

![image](https://cloud.githubusercontent.com/assets/2152766/5592770/bf6b862a-91d9-11e4-85e5-cb88c0118b32.png)

**The output it split into three parts.**

1. Statistics
2. Process
3. Results

Statistics provides you with an overview of the currently running environment. This is useful in case something unexpected happens or if you are interested in knowing more about why things happened the way that they did.

The processing part of the output is a live stream of events currently taking place during a publish. It will update to reflect what plug-in is currently processing and provide for any output generated for each of them, along with any warning or information messages.

Finally, the results section provides users with a summary of what has happened. Typically resulting in a "Success" or "Failure" along with some message for further information.