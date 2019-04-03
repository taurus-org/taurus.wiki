# Delay or Disable Tango Events in Taurus
(this recipe was "stolen" from an internal doc from Sergi Rubio)

**Warning:** this uses an experimental API and may break some widgets

GUI's subscribing to hundred of events may have an slow startup
It has been partially solved in Tango > 9.2.6, anyway you may try this recipe to start the GUI in polling mode and subscribe events later.

At the beginning of your `__main__` method:

```python
from taurus.qt.qtcore.util.emitter import DelayedSubscriber
 
print('Disabling events '+'<'*40)
print(type(options.no_tango_events),options.no_tango_events)
taurus.Manager().changeDefaultPollingPeriod(9000)
taurus.Factory('tango').set_tango_subscribe_enabled(0)
```

To reenable events and start Delayed subscription
```python
print('Reenabling events '+'<'*40)
subscriber = DelayedSubscriber('tango',parent=app,
                                sleep=10e3,pause=5)
```


# Create CONDA environment (with py2 and Qt4) for testing Taurus 

It is possible to create a CONDA environment from YML file. This can be useful to create environments with Taurus dependencies in order to test Taurus.

Recipe for creating Conda environment for installing Taurus dependencies for python2 PyQt4. Create YML file (py2_qt4_env.yml) with the following content:
```
name: py2-qt4
channels:
  - anaconda
  - conda-forge
  - tango-controls
dependencies:
  - python=2.7
  - numpy
  - pint
  - future
  - lxml
  - ply
  - pyqt=4
  - cython
  - guidata
  - pytango
```

Create the environment from a terminal:
```
conda env create -f py2_qt4_env.yml
```

Activate the environment:
```
conda activate py2-qt4
```

Install guiqwt from inside the environment:
```
pip install guiqwt
```

Finally, install Taurus from the folder where the code is checked out
```
pip install --no-deps -e .
```
# Create a CONDA environment (with py3 and Qt5) for testing Taurus  

```console
# Install all dependencies with conda
conda config --add channels conda-forge
conda config --add channels tango-controls
conda create -n py3qt5
conda activate py3qt5
conda install python=3 pyqt=5 itango pytango lxml future guidata guiqwt ipython pillow pint ply pyqtgraph pythonqwt numpy scipy

# install taurus and taurus_pyqtgraph in develop mode
git clone https://github.com/taurus-org/taurus.git
pip install -e ./taurus  # <-- Note the -e !!
git clone https://github.com/taurus-org/taurus_pyqtgraph.git
pip install -e ./taurus_pyqtgraph  # <-- Note the -e !!
```