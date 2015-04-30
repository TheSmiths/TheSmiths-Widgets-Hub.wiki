# The Smiths - Widgets Hub
This wiki will gather all documentation and links about libraries, widgets and modules developed by 
Smiths members. Juste above are summarized guidelines we are folloing in order to maintain a clear,
flexible and consistent architecture in our work. Any contributor may also follow those guidelines.
There is no need to say that all designed component are designed to be used in an **Alloy** context.


## About naming things
To be clear about how to name things and because there is no real convention about it, here are some
definitions. 

- **Library**: A set of *JavaScript* files that supplies additional core features/functionality to the app through a
  well-defined and well-documented public API. In other words, a library is a commonJS module which
  may be required all the same and which doesn't expose any view.

- **Module**: A module is an extension of Titanium supplies additional core features/functionality
  to the app through a well-defined and well-documented public API. A module is written in a
  platform's native language (*Java* or *Objective-C*) and exposes a *JavaScript* API. More about
  modules [right here](http://docs.appcelerator.com/titanium/3.0/#!/guide/Titanium_Module_Concepts).

- **Widget**: Independant application parts that are able to take place in a larger context/app are
  called widgets. Whereas it can be explicitly justified, there is no reason to develop a widget
  that as no view; a library will do the job in such a case. More about widgets [right
  here](http://docs.appcelerator.com/titanium/3.0/#!/guide/Alloy_Widgets).

- **Component**: A component refers to either a library, a module or a widget.

## Style Guide Driven Development

To maintain a wiki/guideline for our components:  

1. We have a github organisation called [TheSmiths-Widgets](https://github.com/TheSmiths-Widgets)
2. We create a new repository for each widget
3. We link this widget as a submodule in [TheSmiths-Widgets-Hub repository](https://github.com/TheSmiths/TheSmiths-Widgets-Hub)
4. We write documentation for the widget in [TheSmiths-Widget-Hub wiki](https://github.com/TheSmiths/TheSmiths-Widgets-Hub/wiki/)

### General guidelines
- A component should be defined in its own repository
- A component should contain a folder `doc` and `test`; The content of those folders remains obvious. 
- A component should contain a `README.md` file that summarize the documentation. The same file will be
  used in this wiki. 

### Library guidelines
- A library should contain a root file named accordingly to the repository, without any caps, and
  with words seperated by a union '-'.
- A library may require other libraries; They have to be added as submodules and placed inside a
  `lib` folder.


### Links and resources
- https://github.com/CaffeinaLab/Trimethyl/wiki  
- http://www.smashingmagazine.com/2015/04/13/an-in-depth-overview-of-living-style-guide-tools/
