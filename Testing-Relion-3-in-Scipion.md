# Testing Relion 3 protocols in Scipion 

Here you can find the basic instructions about how to test Relion 3 protocols in Scipion.

### Change to the correct branch:

This branch is based in the latest stable release **v1.2.1 (Claudio)**, so it is recommended to use that one as the starting point. You will also need to have build Scipion from the source code. 

Add my remote from GitHub if you don't already have it, update the info and change to the proper branch.
```
git remote add jmrt https://github.com/delarosatrevin/scipion.git
git fetch jmrt
git checkout sdevel-relion3
```

From there, you need to compile the Xmipp code by:
```
./scipion install -j 5
```

If you don't have already a working v1.2.1 Scipion, you can install it from source following the normal procedure (using GitHub) described here: https://github.com/I2PC/scipion/wiki/How-to-Install-Scipion-from-sources

### Installing Relion 
Unfortunately, still Relion 3 is not being installed from the `./scipion install` command. 
So you will need to install Relion 3 beta if you haven't do it yet.

After you have a working version of Relion 3, you can link it from the `scipion/software/em` folder
```
cd scipion/softare/em
ln -s /path/to/your/relion-3-installation relion-3.0
```

Edit your config file in: `~/.config/scipion/scipion.conf` and set your RELION_HOME to 3.0, it should be like this:
```
RELION_HOME = %(EM_ROOT)s/relion-3.0
```

### Running a basic test
To make sure that it is working, run the following test (you need to have a graphic card):
```
scipion test tests.em.workflows.test_workflow_relion3.TestWorkflowRelion3Betagal
```

### Provide feedback

Thanks in advance for testing it, your feedback will be very helpful. Feel free to contact me or to submit issues to this repository.




