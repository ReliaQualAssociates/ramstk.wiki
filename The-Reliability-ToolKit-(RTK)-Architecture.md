As discussed in the Introduction, the Reliability ToolKit (RTK) is based on the concept of modules.  Each of these modules, as well as the overall RTK application, is built using the model, view, controller (MVC) architecture.

The view component of the MVC is, currently, a Multi-Window Interface (MWI) graphical user interface (GUI).  These three windows are referred to as the ListBook, ModuleBook, and WorkBook.  Each RTK module then provides a ListView, ModuleView, and WorkView to embed in the associated Book.

# Model, View, Controller (MVC)
As mentioned, the Reliability ToolKit (RTK) uses a model, view, controller (MVC) architecture.  Every RTK module has each of these three parts; the view component may consist of one or more ListView, one ModuleView, and up to one WorkView for a single RTK module.

The package [pypubsub](https://pypi.python.org/pypi/PyPubSub/3.3.0) is used to communicate actions from the data model to the data view, bypassing the data controller.  That is, the data controller is primarily focused on sending user requests to the data model for processing.

Using the MVC architecture as the generic structure of each RTK module, including the overall application itself, allows new modules to be added with relative ease.  This also requires each component to have some generic methods and to perform certain actions.  Each of the components is described in the following sections.

## Model
See the file ModelTemplate.py in the devtools directory for the data model template.

## Controller
See the file ControllerTemplate.py in the devtools directory for the data controller template.

## View
### ListBook
See the file ListBookTemplate.py in the devtools directory for the ListBook template.

### ListViews
See the file ListViewTemplate.py in the devtools directory for the ListView template.

### ModuleBook
See the file ModuleBookTemplate.py in the devtools directory for the ModuleBook template.

### Moduleviews
See the file ModuleViewTemplate.py in the devtools directory for the ModuleView template.

### WorkBook
See the file WorkBookTemplate.py in the devtools directory for the WorkBook template.

### Workview
See the file WorkViewTemplate.py in the devtools directory for the WorkView template.

### Assistants
In addition to the three views associated with each RTK module, there may also be an Assistant package.  The assistant package should contain helper classes and functions for the RTK module.  Possible assistant classes that should be provided for an RTK module are:

   * Add\<Module\> to assist in adding a new RTK<Module> record to the open RTK program database.
   * Import\<Module\> to assist in importing <MODULE> record information from an external file.  These should support, at minimum, delimited text files (*.csv), flat text files (*.txt or other extension), Excel files (*.xls, *.xlsx), and OpenOffice/LibreOffice files (*.ods).
   * Export\<Module\> to assist in exporting <MODULE> record information to an external file.  These should support, at minimum, delimited text files (*.csv), flat text files (*.txt or other extension), Excel files (*.xls, *.xlsx), and OpenOffice/LibreOffice files (*.ods).

An Assistant package may have more than one assistant class.

See the file AssistantTemplate.py in the devtools directory for the Assistant classes and methods templates.

# RTK Database Design
RTK uses SQLAlchemy to represent objects in both the RTK Common database and in RTK Program databases.  See the file RTKTableTemplate.py in the devtools directory for the RTK\<Table\> template.