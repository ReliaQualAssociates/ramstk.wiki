# Coding Conventions

The Reliability ToolKit (RTK) follows the coding conventions outlined in PEP8 and PEP257 for docstrings to the maximum extent possible.  While this is the coding convention for RTK, there are still violations in the source files.  Every attempt should be made to correct these existing violations whenever a file is being modified for another reason.  However, it is not necessary to fix these in a source file if coding convention violations are the only thing needing changed.

Refer to PEP8 and PEP257 for detailed discussions of the coding conventions used by RTK.

* RTK recommends [yapf](https://github.com/google/yapf) to automatically format source code.
* RTK recommends [pylint](https://www.pylint.org/) to delint code and help find duplicate code for refactoring.
* RTK recommends [pycodestyle](https://github.com/PyCQA/pycodestyle) to check source code against PEP8 standards.
* RTK recommends [pydocstyle](https://github.com/PyCQA/pydocstyle) to check docstrings against PEP257 standards.

# Naming Conventions

The Reliability ToolKit (RTK) follows the naming conventions outlined in PEP8 to the maximum extent possible.  While this is the naming convention for RTK, there are still violations in the source files.  Every attempt should be made to correct these existing violations whenever a file is being modified for another reason.  However, it is not necessary to fix these in a source file if naming convention violations are the only thing needing changed.

Refer to PEP8 for detailed discussions of the naming conventions used by RTK.

The basic building blocks for the various components of the MVC architecture used by RTK are named as follows:

* RTKDataModel which provides the base model for all RTK modules.
* RTKDataController which provides the base controller for all RTK modules.
* RTKBaseMatrix which provides the base matrix view for all RTK modules.
* RTKBaseView which provides the base view for the List View, Module View, and Work View for all RTK modules.
    * RTKListView extends the RTKBaseView to add common List View specific functionality.
    * RTKModuleView extends the RTKBaseView to add common Module View specific functionality.
    * RTKWorkView extends the RTKBaseView to add common Work View specific functionality.

The RTK identifies each as belonging to the RTK project.  An RTK module would be named \<Module\>DataModel (i.e., replace the RTK with the CamelCase name of the module).  Thus, the Revision data model, data controller, module view, and work view are defined as:

    class RevisionDataModel(RTKDataModel):
    class RevisionDataController(RTKDataController):
    class RevisionModuleView(RTKModuleView):
    class RevisionWorkView(RTKWorkView):

"Custom" widgets used to display/manipulate information are derived from the widget toolkit (currently only pyGTK).  The resulting widgets have the same name as the base widget, with RTK prepended to indicate it is customized for use in RTK.  For example:

    * RTKEntry
    * RTKLabel
    * RTKTreeView

"Customizing" the widgets provides a consistent look and feel to the RTK user interface more so than custom methods/functions.  However, some RTK widgets do contain custom methods.