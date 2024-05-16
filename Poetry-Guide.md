# Overview
This guide will provide all the common commands and debugging stuff with poetry.

# Important Things
- Try to avoid using `pip install <package>`!!! Instead use `poetry add <package>`
  - Poetry manages all the of the dependencies and their versioning in the `pyproject.toml`. Using `poetry add` adds your package to this file, while `pip install` does not
- You can probably, maybe, potentially get away with manually editing the `pyproject.toml` file if you know what you're doing (just make sure to update the lock file). **DO NOT**, however, manually edit the `poetry.lock` file.
  - The `poetry.lock` file acts as a sort of step-by-step instruction guide for poetry when installing all of the dependencies in the `pyproject.toml`. As such, it is very sensitive. If you're having problems with the lock file, run the command `poetry lock`. This will completely remake the lock file based on the current contents of the `pyproject.toml`.

# Common Commands
- To install all the packages in poetry (this also reinstalls your current package if you add something to it) use:
  - `poetry install`
  - If you already have things installed, it will just install the things you are missing (and attempt to reinstall the current package???)
- To add a package to poetry use:
  - `poetry add <package>`
- To update the poetry lock file use:
  - `poetry lock`
  - this is helpful when dealing with merge conflicts in the `poetry.lock` file

# Debugging Stuff
Sometimes (a lot of times) poetry likes to act up. Maybe it's because I set things up poorly, maybe it's poetry's fault. Either way, here are some of the tricks I use to debug and some problems I face with poetry.

### Lock file merge conflicts
If you're getting merge conflicts with your lock file, believe it or not, that's a good thing (kinda)! Basically that's just a very clear indication that you need to regenerate your lock file with `poetry lock`. Also be sure to reinstall your packages with `poetry install`! (See below section if you have issues)

### Weird "Cannot install \<package>" issue
When adding reinstalling poetry dependencies, if you ever get an error that looks like this:
<img src="https://github.com/rhit-luttredn/SAD-NNs/assets/90201325/77bd8cf9-3b81-473e-9cef-4f476c074f96" alt="drawing" height="300"/>

Get used to it because it will probably happen a lot :)

For some reason the package that poetry is having issues with is almost always numpy. I have no clue why and it angers me every time. The best work around I've found is to 
1. go to my virtual environment's folder (use `which python` if you don't know where that is)
2. navigate to `lib/python3.11/site-packages/`. 
3. towards the top you will see folders with the name of your package but the first letter is replaced with a "~"
   - So for numpy you'll see `~umpy` and `~umpy.libs`
4. delete those folders
5. run `poetry install`

If that didn't work, check inside those folders and see if they contain a `.nfs` file. If they do you will need to determine the process that is holding them and kill it:
1. navigate to the folder with the .nfs
2. Use `fuser .nfsXXXX` to determine the pid
   - the output will look something like: `/home/luttredn/senior-research/.venv/lib/python3.11/site-packages/~umpy.libs/.nfs0000000105198aba00000419: 1432844m`
3. That `1432844` will be the pid of your process
4. Check that you're ok with killing the process with `ps -p 1432844 -o comm=`
5. If you're all good, kill it with `kill 1432844`
6. You should now be able to remove the goofy folders and run poetry install

### Your command line starts with `(sad-nns-py3.11)` instead of `(.venv)`
If this is true, you should double check that poetry is using the virtual environment you made (spoiler: it probably isnt)
- Run `which python` and if it isn't pointing the venv you made, then for some reason, poetry probably made it's own venv.
I don't know how to reproduce this and it never happened to me, only 2 of my teammates. We also have no idea how to fix it because whenever we tried using our own virtual environment, poetry threw a fit. Best advice: deal with it the best you can. Good Luck!

### If all else fails...
Sometimes, everything you try fails. I've learned that instead of fighting poetry, often times it's easier to just bomb it! Simply just delete your virtual environment and go through the steps to remake it. Hopefully you haven't been installing stuff with pip :)
