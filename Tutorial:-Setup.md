You are now ready to get started with the tutorial content.

![image](https://cloud.githubusercontent.com/assets/2152766/5592743/5f2f5972-91d8-11e4-9418-6ee42b894643.png)

In this step, you will become familiar with some typical assets, learn how to initiate a publish with the default plug-ins and inspect the resulting output.

In the `tutorial-1-man-and-hand` directory, run this command:

```bash
git checkout -f step-0
```

This resets your workspace to step 0 of the tutorial, which is a skeleton directory layout and Maya launch wrapper. We will customise this wrapper next.

![image](https://cloud.githubusercontent.com/assets/2152766/5592756/ce470bd4-91d8-11e4-8e1e-34e0a797eb63.png)

### Wrapper

![image](https://cloud.githubusercontent.com/assets/2152766/5592763/41c1ebce-91d9-11e4-9d87-dae094661eaf.png)

The wrapper is a Python script that does a few simple things. Its primary objective is to initialise environment variables for use with Pyblish and plug-ins related to this tutorial.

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
