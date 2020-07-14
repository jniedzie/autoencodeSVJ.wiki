## Setting up the python environment

Navigate to the repository head directory, and then do

```
source default.sh
```

## Starting jupyter server

On your **local** computer (i.e. the one you didn't ssh to), run the command

```Bash
ssh -N -f -L localhost:8888:localhost:8889 <username>@<hostname>
```

For example, if I wanted to do this on lxplus, I would run

```Bash
ssh -N -f -L localhost:8888:localhost:8889 jniedzie@lxplus7.cern.ch
```

This sets up a tunnel between your local computer and the server you are on, over which the server can forward jupyter notebook information. 

Next, run the following on your **remote** server:

```Bash
jupyter notebook --no-browser --port=8889
```

This will start a jupyter server, which will take over the terminal. To stop this server, use the `Control + C` stopping command.

## Running Jupyter notebook

To access the server from your host computer, go into a web browser and navigate to `localhost:8888/tree`. This will take you to an interactive screen showing the directory you were in when you ran the 'jupyer notebook' command above. You can navigate around from there, and create a new notebnook using `new -> Python2`. You can also experiment with other types of notebooks, such as the `ROOTC++` notebook. 

</br>