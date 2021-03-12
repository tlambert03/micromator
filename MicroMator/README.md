# **MicroMator**
###### A python solution to complex Microscopy protocols using Micromanager.

Using the full potential of a microscope platform can be a daunting task today.
Even after fully mastering control software such as Micromanager or LasX, there are still many obstacles to overcome such as:
- No easy incorporated live image analysis during acquisition.
- No easy way to introduce feedback loops or live microscope changes during acquisition.
- Different labs have different software and needs which can limit sharing.

The aim of MicroMator is to help tackle those issues.

#### MicroMator's key features:
- *Event* system that allows user to design and create interactive feedback loops such as:
  - if more than 100 cells in screen open a microfluidic pump
  - if out of focus warn user
  - shine specific dynamically calculated light patterns using a DMD like device
  - and many more
- modular design using clear and flexible API
- set of default implemented live image analysis modules and an easy way of adding support for mores
  - [CellStar](https://www.cellstar-algorithm.org/) (brightfield yeast segmentation and tracking)
  - a simple average pixel calculation using numpy.
- microscope module that uses [Micromanager](https://micro-manager.org/)'s generic & open source framework and its Python library, [MMCorePy](https://micro-manager.org/wiki/Using_the_Micro-Manager_python_library).
- comprehensive data & metadata organization
- extensive logging system
___

## How does MicroMator work?
The core of the software consists of a few different modules:
- The **Microscope module**, that is in charge of acquiring the raw images, according to the acquisition protocol, the different channels and positions the user has pre-set at the start of the experiment.
- The **ImageAnalysis module**, that calls the software that extracts from the raw images the relevant information (average pixel values, segments and tracking of single cells, and much more). The analyzed data is then stored in a simple structure easily readable by the user and other modules.
- The **Event module**. Each *Event* is composed of a *Trigger* class that will decide when the *Effect* of the *Event* is triggered. An *Event* can act upon the protocol, the positions, the channels, the microscope or even the microfluidic device.

*Diagram of the Event System*

![Event system](/docs/Event_sytem.png "Diagram of the Event System")

*simple scheme of the MicroMator flow*

![MicroMator Flow](/docs/MicroMator_Flow.png "MicroMator flow")

___

## How to install MicroMator?
##### Requirements:
- Windows (only tested with **Windows 10**)
- Python (**3.6 only** as micromanager's newer releases aren't fully python 3.7 compatible yet!)
  [How to switch python versions using anaconda](/docs/python3x_to36.md)
- Specific Micromanager 2.0 beta version. Link [.exe](https://valelab4.ucsf.edu/~MM/nightlyBuilds/2.0.0-beta/Windows/MMSetup_64bit_2.0.0-beta3_20171106.exe)
- Specific compilation of the micromanager python wrapper. Link to the [github](https://github.com/zfphil/micro-manager-python3)
- if using CellStar yeast & tracking software. Link to [CellStar webpage](https://www.cellstar-algorithm.org/)

##### Installing with pip:
```
pip install -i https://test.pypi.org/simple/ MicroMator
```

**Please make sure micromanager's python library is in the python path.** In order to do so add a custom.pth file in the site-packages folder. In this file add micromanager like so:
```
C:\Program Files\Micro-Manager
C:\My\Library
D:\Some\Other\Path
```

The user is expected to edit the *default_options.json*
file and input the correct paths and device names to the various modules (this should only be done once).

A good understanding of Micromanager will help greatly. Link to [Micromanager user guide](https://micro-manager.org/wiki/Micro-Manager_User%27s_Guide)

[demo_example.zip](/demo_example.zip) contains :
 - sample bright-field images from 2 positions and 7 frames
 - the micromanager version needed
 - the MMCorePy version needed
 - the configuration file for a simulation run

___

## How to use MicroMator?

```
Usage:
  micromator [options]

Options:
   -h           help shows all the available options.
   -m           if enabled, will use the microfluidics module.
   -a <module>  c(ellstar), n(umpy) or false will enable the corresponding image analysis module.
   -e           if enabled, uses events module.
   -gui         if enabled, disables all GUI.
   -path        if enabled, reads subsequent path to .json file
```
Calling ```micromator``` without any option will launch a window that will allow the user to select the different modules and options need for his experiment in a more user friendly way.

Please note that the ``-gui`` option will disable all GUI and should be used in conjunction with the ``-path`` option in order to have the user customize his MicroMator experiment.

![multidwindow](/docs/Micromator_envGUI.png "MicroMator experiment options window")

Once the customization GUI is closed and the options saved, MicroMator will generate a set of folders that will act as storage for all the data relevant to the current experiment. The user is then prompted to generate the initial parameters for the experiment, aka the positions the user deems interesting, and all the acquisition loop information. These parameters are then written in the **.pos** and **.acq** files respectively :
- **.acq** file is a json file that is generated automatically when saving the Parameters for the acquisition of the experiment from the multidimensional acquisition window.
Please note that this file could be taken from a previous experiment

*Micromanager window to generate & save the .acq file*

![multidwindow](/docs/multidwindow.png "Micromanager window to generate & save the .acq file")

- **.pos** file is also a json file that is generated by saving the saved positions from Micromanager’s position window.

*Micromanager window to generate & save the .pos file*

![Stage Pos](/docs/Stage_Pos_list.png "Micromanager Window to generate & save the .pos file")

**Once done make sure to close Micromanager!**

Closing Micromanager is necessary because the python API cannot load the micromanager configuration if it's already loaded in the GUI

Readying up will initiate the loading of the configuration file by the Microscope Controller Module.
When the user is ready, pressing the start button will launch the experiment.

___

### Advanced Guide
Since MicroMator was built in a modular way, the user can choose to write his/her own modules.

#### Microscopy module
MicroMator uses Micromanager as a base for controlling the microscope. Micromanager comes with several ways to manipulate your microscope but here mainly 2 are interesting for us:
- Micromanager’s GUI (ImageJ Plugin)
- python Library (MMCorePy)

Here is a link to the [Micromanager wiki](https://micro-manager.org/wiki/Micro-Manager%20Project%20Overview)

As explained previously, micromanager's GUI is used to generate the experiments initial conditions, such as the number of time steps, the different channels and the interesting positions for the user.
Once the metadata for the experiment is set Micromator's Microscopy module will read, save this data and then execute the acquisition.

#### Image Analysis module

Once an experiment has started, MicroMator will initialize the images generated.
MicroMator comes with 2 default image analysis modules, CellStar & an average pixel value calculator that uses numpy.
However, new modules can be incorporated. An analysis module must contain:
- An ```Analysis``` class with a ```looper()``` method.
the *looper* method is called after every new frame and should go through all the newly acquired images after every new timestep.

Here is a link to a detailed guide on how to implement a new [Analysis module](/docs/analysis_details.md)

When the analysis is done, the data is stored in relevant structures explained below.

#### Data management objects

##### Images & Analyzed data management

*Diagram of the Data Structure*

```
├── Frame0
│   ├── Image Position 0
│   │   ├── Cell 0
│   │   ├── Cell 1
│   │   └── ...
│   ├── Image Position 1
│   │   ├── Cell 0
│   │   └── ...
│   └── ...
├── ...
│
└── Frame n
    ├── Image Position 0
    │   ├── Cell 0
    │   ├── Cell 1
    │   └── ...
    ├── Image Position 1
    │   ├── Cell 0
    │   └── ...
    └── ...
```
- *Frame* instance is generated per time step. The main attribute of this class is a list that contains all the individual *Image* classes.
- *Image* instance is generated per position. The *Image* class contains all the relevant attributes of an *Image* taken from the microscope, notably a list of *Cell* instances.
- *Cell* instance is generated per individual cell found. The Cell class contains all the relevant attributes needed to store the information of single cell (i.e. fluorescence levels, coordinates, etc...)

##### Metadata management
MicroMator stores all the parameters in a few separate objects:

- *Protocol* class stores all the information regarding the microscope acquisition loop.
- *Channel* class stores all the channels the user will need for an experiment.
- *Position* class stores all the different positions the user saves for the experiment.

It’s from these objects that the various modules get their parameters.
Analyzed Data gets stored in Frame, Image and Cell objects.

When the experiment starts, MicroMator creates various folders & subfolders to store all the relevant information that is generated during the experiment, i.e. raw images, analyzed images, protocols, positions, logs etc…

*MicroMator Folder Architecture*

```
├── LabExperiments
    ├── user1
    │   ├── project1
    │   │   ├── date_experiment1
    │   │   │   ├── Acquisitions
    │   │   │   ├── Analysis
    │   │   │   ├── Logs
    │   │   │   ├── Models
    │   │   │   └── Protocols
    │   │   └── date_experiment2
    │   │       ├── Acquisitions
    │   │       ├── Analysis
    │   │       ├── Logs
    │   │       ├── Models
    │   │       └── Protocols
    │   └── project2
    │       └── ...
    ├── user2
    │   ├── project1
    │   │  └── ...  
    │   └── ...
    └── ...
```


#### Event module

- the *Trigger* object, that must contain a ```check(*args, globadict)``` function, that should return ``True`` when the event needs to be triggered (i.e. – number of cells > 200, it’s 15:30, etc…) or False.

*Trigger example*

```python
class Exptime:
    '''trigger when given argument equals global timer
    '''
    def __init__(self, arguments, globaldict):
        '''Args:
            arguments(int): an int representing time in seconds
            globaldict(dict): the dictionnary with all the global signals used to communicate betweeen different modules.
          example of one key of this dictionnary: 'INIT': GLOBALVARS.Value('i', False), #Bool that contains the Start signal for the GUI & the Acqu loop
        '''
        self._value = arguments
        self.globaldict = globaldict

    def check(self, globaldict):
        '''will return True if self.globaldict['EXPTIMER'].value == value
        Args:
            globaldict(dict): the dictionnary with all the global signals used to communicate betweeen different modules.
          example of one key of this dictionnary: 'INIT': GLOBALVARS.Value('i', False), #Bool that contains the Start signal for the GUI & the Acqu loop
        '''
        trigger = self._value == globaldict['EXPTIMER'].value
        if trigger:
            logger('timed event at {} triggered'.format(globaldict['EXPTIMER'].value))
        return trigger
```

- the *Effect* object, that must contain an ```act(*args, globaldict)``` function. This function doesn’t need to return anything as it’s calling is only when the *Trigger* object is True. In this function the user will write what the effect of the Event is when it’s triggered.

*Effect example*

```python
class Open_channel:
    '''this effector method opens channel
    '''
    def __init__(self, channel, acq_engine):
        '''Args:
            channel(object) : the channel wished to use for pic
            acq_engine(object): the microscope scripting object
        '''
        self.channel = channel
        self.acq_engine = acq_engine

    def act(self, globaldict=None):
        '''this effector method opens the given channel
        Args:
            position(object): the Position object
            globaldict(dict): the dict with all the global signals
        '''
        logger(self.channel)
        self.acq_engine.mmc.setConfig(self.acq_engine.config, self.channel.name)
        self.acq_engine.mmc.setExposure(self.channel.exposure)
        self.acq_engine.mmc.waitForSystem()
```


All the *Events* are then created in a python function that return the list of *Event* objects

```python
import MicroMator.Events.manager as manager
import MicroMator.Events.trigger as trigger
import MicroMator.Events.effect as effect
from DataManagement.protocol_structure import Channel

def create_events(mmc, globaldict):
    '''this is the functions that users will use to define their events
    Args:
        mmc(object): the MMCorePy object
        globaldict(dict): the dictionnary with all the global signals used to communicate betweeen different modules.
          example of one key of this dictionnary: 'INIT': GLOBALVARS.Value('i', False), #Bool that contains the Start signal for the GUI & the Acqu loop
    '''
    #Global EVENT parameters
    #list where all the created events are put
    events_list = []
    #the acquisition engine instance
    acq_engine = mmc
    #the Frame object instance where the data from the image analysis is stored
    dataframe = mmc.dataframe
    #list of all Positions
    allpos = mmc.positions

    #SPECIFIC EVENT: trigger channel CFP with 120 exposure 100 seconds into experiment
    #create the trigger
    mychannel = Channel('EVENT', name='CFP', exposure=120)
    mytrigger = trigger.Exptime(100)
    #create the effect
    myeffect = effect.Open_channel(mychannel, mmc)
    #create the event
    event_blue_light_if_time = manager.Event(mytrigger, myeffect)
    #add it to the list
    events_list.append(event_blue_light_if_time)

    return events_list
```
