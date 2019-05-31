The implementation second option for an online analysis interface has been started. With his method we serve the live plots into the browser of any machine in the control room (currently only one at a time). 

The online analysis code is still run on an `exflonc` (ONC) node. With the help of the python module `datashader` even large data sets can be visualized fast (tested with 2Hz emulated live signal 400k points tof trace, but benchmarks indicate 10Hz is possible).

The generated graphs are interactive, allowing you to zoom into the plot or to move it within the frame of the plot. It (easily) possible to synchronize the view for 2 plots (eg zoom and axis ranges coupled, still interactive). 

![Screenshot_from_2019-05-27_23-06-11](/uploads/1d1d015c98b876c44610a256fcc29869/Screenshot_from_2019-05-27_23-06-11.png)

# Prerequisites
To be able to use the codes developed for the SQS NQS module, additional python modules have to be installed on ONC. You can ask CAS to assist you with that, since ONC nodes have no internet access it is not as easy as usually. As of today (27.05.19) the following modules are missing:
1. **UPGRADE:** ipywidgets (v7.4.2)
2. **UPGRADE:** bokeh (v1.1.0)
3. datashader (v0.7.0) + dependencies:
    - param (v1.9.0)
    - dask (v1.2.2)
    - colorcet (v2.0.1)
    - distributed (v1.28.1)
    - pyct (v0.4.6)
4. holoviews (v1.12.3) + dependencies:
    - pyviz-comms (v0.7.2)

*Already installed dependencies where not mentioned)*

# How to run existing scripts

in the following example we execute from the scripts directory a command that serves a bokeh test file on exflonc36 at port 4997 (can choose freely from not used ports) and it allows also that the generated webpage can be called externally by typing `exflonc36:4997` into the adress bar.

```
bokeh serve d-bjoerns_testy_bokeh_live.py --port 4997 --allow-websocket-origin exflonc36:4997
```
for debugging:

```
bokeh serve d-bjoerns_testy_bokeh_live.py --port 4997 --allow-websocket-origin exflonc36:4997 --log-level debug
```

*note: in order to see plots either a karabo emulated stream needs to be started in advance or a real live stream must be present. The `source` variable (hardcoded) in the python file needs to be configured accordingly*



