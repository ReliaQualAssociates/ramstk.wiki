# RTK Requirements Listing

The following represents an incomplete listing of RTK requirements/specifications.  Developing engineering specifications follows the basic process:

    Stakeholder provides input --> Input converted to requirement (qualitative description of what) --> Requirement converted to engineering specification (quantitative description of what, how, when, where)

RTK stakeholders can provide their input by submitting a ticket.  Bug reports are as much stakeholder input as are feature requests.

## Application Functionality

1. The Reliability ToolKit (RTK) shall provide the following functionality:
    1. Revision
    2. Function
    3. Requirement/Specification
        1. The Requirement/Specification module shall provide a means to capture stakeholder inputs (i.e., customer requirements).
        2. The Requirement/Specification module shall provide a means to prioritize stakeholder inputs.
            * House of Quality may be supported.
        3. The Requirement/Specification module shall provided the ability to perform requirements analysis.
    4. Hardware
        1. The Hardware module shall provide the ability to perform RAMS analyses:
            1. Reliability allocation and apportionment shall be supported.
                * Equal apportionment shall be supported.
                * AGREE apportionment shall be supported.
                * ARINC apportionment shall be supported.
                * Feasibility of Objectives shall be supported.
            2. Hazards analysis shall be supported.
            3. Reliability predictions/assessments shall be supported.
                * Similar item analysis shall be supported.
                * MIL-HDBK-217F, Notice 2 Parts Count shall be supported.
                    I.4.1.3.3 MIL-HDBK-217F, Notice 2 Parts Stress shall be supported.
                    I.4.1.3.4 NSWC-11 (Mechanical) shall be supported.
                    I.4.1.3.5 User-specified hazard rate shall be supported.
                    I.4.1.3.6 User-specified mean time between failure (MTBF) shall be supported.
                    I.4.1.3.7 Parametric statistical distribution at time (T) shall be supported.
                    I.4.1.3.8 An RTK Program shall support mixing of these methodologies.
                I.4.1.4 (Design) Failure Mode and Effects Analysis shall be supported.
                I.4.1.5 Criticality Analysis (FMECA) shall be supported.
                    I.4.1.5.1 MIL-STD-1629A, Task 102 shall be supported.
                    I.4.1.5.2 Risk Priority Number (RPN) shall be supported.
                I.4.1.6 Physics of Failure (PoF) (a.k.a. Damage Modeling) shall be supported.
                I.4.1.7 Robust Design may be supported.
                I.4.1.8 Reliability Block Diagrams (RBD) may be supported.
                I.4.1.9 Fault Tree Analysis (FTA) may be supported.
                I.4.1.10 Reliability Centered Maintenance (RCM) may be supported.
                I.4.1.11 Preventive Maintenance Optimization (PMO) may be supported.
        I.5 Software
        I.6 Testing
            I.6.1 The testing module shall support planning and evaluation of the following types of test:
                I.6.1.1 Accelerated Life Testing (ALT) may be supported.
                I.6.1.2 Environmental stress screening (ESS) may be supported.
                I.6.1.3 Highly Accelerated Life Testing (HALT) may be supported.
                I.6.1.4 Highly Accelerated Stress Screening (HASS) may be supported.
                I.6.1.5 Reliability Growth Testing (RGT) shall be supported.
                    I.6.1.5.1 The Duane model shall be supported.
                    I.6.1.5.2 The Crow-AMSAA model shall be supported.
                    I.6.1.5.3 The Crow Extended model may be supported.
                    I.6.1.5.4 The SPLAN model may be supported.
                    I.6.1.5.5 The SSPLAN model may be supported.
                I.6.1.6 Reliability Demonstration/Qualification Testing (RDT/RQT) may be supported.
                I.6.1.7 Production Reliability Assessment Testing (PRAT) may be supported.
        I.7 Validation
        I.8 Incident
        I.9 Survival

## Application Architecture

2. Application Architecture
    1. The application shall use a database to store data associated with an engineering development program.
        1. The SQLite3 database shall be supported.
        2. The MySQL/MariaDB database may be supported.
        3. The postgresql database may be supported.
    2. The application shall use the model, view, controller (MVC) architecture.
        1. The following modules are not required to follow the MVC architecture, thus are not required to have a model:
            * Program configuration (Configuration)
            * Utility functions (Utilities)
            * GTK widget functions (gui.gtk.Widgets)
        2. The following modules are not required to follow the MVC architecture, thus are not required to have a controller:
            * Program configuration (Configuration)
            * Utility functions (Utilities)
            * Data access object (dao.DAO)
            * GTK widget functions (gui.gtk.Widgets)
        3. All (data) models shall satisfy the following:
            1. Models shall be Python classes.
            2. Models shall be named \<Module\>DataModel.
            3. Models shall have the attributes summarized in the following table.

| Attribute |           Purpose                                                               | Default |  Scope   |
| :-------: | :------------------------------------------------------------------------------ | :-----: | :------: |
| last_id   | Keep track of the last used <MODULE> ID.                                        | None    | Instance |
| dao       | The Data Access Object used to communicate with the RTK Program database.       | Assigned| Instance |
| tree      | Tree() to hold references to each of the records from the RTK Program database. | Tree()  | Class    |

      II.3.4 The tree variable shall use the <module>_id as the Node identifier.  
      II.3.5 The Nodes in the tree variable shall contain an instance of one of the RTK<Module> objects as it's data element.
      II.3.6 The model shall be responsible for database interactions via the DAO class.
      II.3.7 All models shall have the following, minimum, methods:

         * __init__()
         * select(<module>_id)
         * select_all(<parent>_id)
         * insert()
         * delete()
         * update(<module>_id)
         * update_all()

         II.3.7.1 The __init__() Method shall satisfy the following:

            II.3.7.1.1 The __init__() method shall initialize all private and public instance attributes.

         II.3.7.2 The select() methods shall satisfy the following:

            II.3.7.2.1 The select() method shall retrieve a single record from the open RTK Program database.  The record retrieved shall be the record with the primary key equal to <module>_id, where <module> is from this :ref:`_module_list` list.  The select() method actually retrieves the object from the <MODULE> tree whose node ID is equal to the <module>_id.
            II.3.7.2.2 The select() method shall return a (int, str) tuple where the first element is the error code and the second element is the associated error message.

         II.3.7.3 The select_all() method shall satisfy the following:

            II.3.7.3.1 The select_all() method shall retrieve all the records for the specific <MODULE> from the open RTK Program database.  
            II.3.7.3.2 If the requested records are dependent on another module, the select_all() method shall be passed the <parent>_id.
            II.3.7.3.3 The select_all() method shall create a treelib Tree() holding the RTK<Module> instance for each database record.  The Tree() will contain either a flat list or hierarchical list depending on the nature of the RTK module in question.
            II.3.7.3.4 The select_all() method shall return a (int, str) tuple where the first element is the error code and the second element is the associated error message.
            II.3.7.3.5 The select_all() method shall send the "opened<MODULE>" message.

         II.3.7.4 The insert() method shall satisfy the following:

            II.3.7.4.1 The insert() method shall add a new record to the appropriate RTK Program database table and insert it into the <Module> Tree().
            II.3.7.4.2 The insert() method shall return a (int, str) tuple where the first element is the error code and the second element is the associated error message.
            II.3.7.4.3 The insert() method shall send the 'added<Module>' message.

         II.3.7.5 The delete() method shall satisfy the following:

            II.3.7.5.1 The delete() method shall delete the record from table RTK<Module> whose <module>_id is equal to that passed.
            II.3.7.5.2 The delete() method shall also remove the deleted item from the <Module> Tree().
            II.3.7.5.3 The delete() method shall return a (int, str) tuple where the first element is the error code and the second element is the associated error message.

         II.3.7.6 The update() method shall satisfy the following:

            II.3.7.6.1 The update() method shall save the current values of <Module> attributes to the open RTK Program database for the record associated with <module>_id.  
            II.3.7.6.2 The update() method shall return a (int, str) tuple where the first element is the error code and the second element is the associated error message.

         II.3.7.7 The update_all() method shall satisfy the following:

            II.3.7.7.1 The update_all() method shall save the current value of all the <Module> attributes to the open RTK Program database.
            II.3.7.7.2 The update_all() method shall return a (int, str) tuple where the first element is the error code and the second element is the associated error message.

         II.3.7.8 In addition to those methods described above, an RTK model class can have other methods and functions as necessary to perform all anticipated tasks.

            * calculate()
            * calculate_availability()
            * calculate_cost()
            * calculate_hazard_rate()
            * calcualte_mtbf()
            * calculate_reliability()

            II.3.7.8.1 These methods and functions should return whatever is appropriate and necessary.

   II.4 All (data) controllers shall satisfy the following:

      II.4.1 Controllers shall be Python classes.
      II.4.2 Controllers shall be named <Module>DataController.
      II.4.3 Controllers shall have the attributes summarized in the following table.

         ||   Attribute     ||           Purpose           || Default ||  Scope   ||
         ||     Name        ||                             ||  Value  ||          ||
         || _test           || Suppress code during tests. || False   || Instance ||
         || _configuration  || Current instance of the RTK || Assigned|| Instance ||
         ||                 || Configuration object.       ||         ||          ||
         || _dtm_data_model || The data model associated   || Model() || Instance ||
         ||                 || the controller.             ||         ||          ||

      II.4.4 The controller shall be responsible for logging (DEBUG, IMPORT, and USER) messages from its associated model.
      II.4.5 The controller shall be responsible for publishing pypubsub messages.
      II.4.6 The controller shall publish pypubsub messages after writing the success message to the user log.
      II.4.7 All controllers shall have the following, minimum, methods:

         * __init__()
         * request_select(<MODULE>_id)
         * request_select_all()
         * request_insert(<MODULE>)
         * request_delete(<MODULE>)
         * request_update(<MODULE>_id)
         * request_update_all()

         II.4.7.1 The __init__() method shall satisfy the following:

            II.4.7.1.1 The __init__() method shall initialize all private and public instance attributes.

         II.4.7.2 The request_select() method shall satisfy the following:

            II.4.7.2.1 The request_select() method shall return False on success or True if an error is encountered.
            II.4.7.2.2 The request_select() method shall log all success messages returned by the model's select() method to the RTK User log.
            II.4.7.2.3 The request_select() method shall log all failure messages returned by the model's select() to the RTK Debug log.

         II.4.7.3 The request_select_all() method shall satisfy the following:

            II.4.7.3.1 The request_select_all() method shall return False on success or True if an error is encountered.
            II.4.7.3.2 The request_select_all() method shall log all success messages returned by the model's select_all() method to the RTK User log.
            II.4.7.3.3 The request_select_all() method shall log all failure messages returned by the model's select_all() to the RTK Debug log.

         II.4.7.4 The request_insert() method shall satisfy the follwing:

            II.4.7.4.1 The request_insert() method shall return False on success or True if an error is encountered.
            II.4.7.4.2 The request_insert() method shall log all success messages returned by the model's insert() method to the RTK User log.
            II.4.7.4.3 The request_insert() method shall log all failure messages returned by the model's insert() to the RTK Debug log.
            II.4.7.4.4 The request_insert() method shall publish the 'inserted<Module>' message.

         II.4.7.5 The request_delete() method shall satisfy the following:

            II.4.7.5.1 The request_delete() method shall return False on success or True if an error is encountered.
            II.4.7.5.2 The request_delete() method shall log all success messages returned by the model's delete() method to the RTK User log.
            II.4.7.5.3 The request_delete() method shall log all failure messages returned by the model's delete() to the RTK Debug log.
            II.4.7.5.4 The request_delete() method shall publish the 'deleted<Module>' message.

         II.4.7.6 The request_update() method shall satisfy the following:

            II.4.7.6.1 The request_update() method shall return False on success or True if an error is encountered.
            II.4.7.6.2 The request_update() method shall log all success messages returned by the model's update() method to the RTK User log.
            II.4.7.6.3 The request_update() method shall log all failure messages returned by the model's update() to the RTK Debug log.
            II.4.7.6.4 The request_update() method shall publish the 'updated<Module>' message.

         II.4.7.7 The request_update_all() method shall satisfy the following:

            II.4.7.7.1 The request_save_update() method shall return False on success or True if an error is encountered.
            II.4.7.7.2 The request_update_all() method shall log all success messages returned by the model's update_all() method to the RTK User log.
            II.4.7.7.3 The request_update_all() method shall log all failure messages returned by the model's update_all() to the RTK Debug log.

         II.4.7.8 In addition to those methods described in the previous sections, an RTK controller class can have other methods and functions as necessary to perform all anticipated tasks.

            * request_calculate()
            * request_calculate_availability()
            * request_calculate_cost()
            * request_calculate_hazard_rate()
            * request_calculate_mtbf()
            * request_calculate_reliability()

            II.4.7.8.1 These methods and functions should return whatever is appropriate and necessary.

   II.5 All (data) views shall satisfy the following:

      II.5.1 There shall be a multi-window interface (MWI) consisting of three windows for the view.
      II.5.2 There may be an optional single window interface (SWI) consisting of three regions for the view.
      II.5.3 The windows (MWI) or regions (SWI) shall be referred to as the:

         * ListBook
         * ModuleBook
         * WorkBook

      II.5.4 Books shall be Python classes.
      II.5.5 There shall be three different types of views:

         * Listview
         * Moduleview
         * Workview

      II.5.6 Views shall be Python classes.
      II.5.7 Views shall be embedded in their appropriate Book.
      II.5.8 Views shall present error, warning, and information messages to the user during runtime.  These messages may be similar to messages written to the logs by the controller, but are not required to be.  The intent is to provide the user with the most descriptive messages possible. 
      II.5.9 The error, warning, or information dialog shall be launched by the method or function raising the error.
      II.5.10 The View component shall provide Assistant classes for directed user data entry.
      II.5.11 The ListBook shall satisfy the following:

         II.5.11.1 The ListBook shall be a subclass of the gtk.Window().
         II.5.11.2 The ListBook shall have the attributes summarized in the following table.

            ||   Attribute    ||           Purpose           ||    Default     ||
            ||     Name       ||                             ||     Value      ||
            || notebook       || a gtk.Notebook() to contain || gtk.Notebook() ||
            ||                || the Listviews.              ||                ||

         II.5.11.3 The ListBook shall have the following methods:

            * __init__()

            II.5.11.3.1 The __init__() method shall satisfy the following:

                II.5.11.3.1.1 The __init__() method shall initialize all private and public instance attributes.

      II.5.12 The ModuleBook shall satisfy the following:

         II.5.12.1 The ModuleBook shall be a subclass of the gtk.Window().
         II.5.12.2 The ModuleBook shall have the attributes summarized in the following table.

            ||   Attribute    ||           Purpose           ||    Default     ||
            ||     Name       ||                             ||     Value      ||
            || notebook       || a gtk.Notebook() to contain || gtk.Notebook() ||
            ||                || the Moduleviews.            ||                ||

         II.5.12.3 The ModuleBook shall have the following methods:

            * __init__()

            II.5.12.3.1 The __init__() method shall satisfy the following:

                II.5.12.3.1.1 The __init__() method shall initialize all private and public instance attributes.

      II.5.13 The WorkBook shall satisfy the following:

         II.5.13.1 The WorkBook shall be a subclass of the gtk.Window().
         II.5.13.2 The WorkBook shall have the attributes summarized in the following table.

            ||   Attribute    ||           Purpose           ||    Default     ||
            ||     Name       ||                             ||     Value      ||

         II.5.13.3 The WorkBook shall have the following methods:

            * __init__()

      II.5.14 All ListViews shall satisfy the following:

         II.5.14.1 An RTK module may have zero or more ListViews.
         II.5.14.2 Listviews shall be a subclass of the gtk.ScrolledWindow().
         II.5.14.3 ListViews shall have, but are not limited to, the attributes summarized in the following table.

            ||   Attribute    ||           Purpose           ||    Default     ||
            ||     Name       ||                             ||     Value      ||
            || treeview       || a gtk.Treeview() to display || Assigned       ||
            ||                || the flat or hierarchical    ||                ||
            ||                || list of the <MODULE>'s      ||                ||
            ||                || records in the RTK Program  ||                ||
            ||                || database.                   ||                ||
            || tab_label      || a gtk.HBox() containing the || Assigned       ||
            ||                || following two widgets:      ||                ||
            ||                ||                             ||                ||
            ||                || * image: a gtk.Image() to   ||                ||
            ||                ||   display the page's icon in||                ||
            ||                ||   the RTK Listbook's        ||                ||
            ||                ||   gtk.Notebook() tab.       ||                ||
            ||                || * label: a gtk.Label() to   ||                ||
            ||                ||   display the name of the   ||                ||
            ||                ||   page in the RTK ListBook's||                ||
            ||                ||   gtk.Notebook().           ||                ||
            || _dtc_data_controller || The data controller used to || Assigned       ||
            ||                || communicate with the model. ||                ||

         II.5.14.4 ListViews shall be used to display information related to the selected RTK module.  This information can be displayed in one of three ways:

            * Flat lists
            * Hierarchical lists
            * Matrix

            Generally the information displayed in the Listview is not 
            **directly** related to the RTK module selected for display.  For 
            example, the Revision module displays the following lists:

            * Usage profiles in a hierarchical list
            * Failure definitions in a flat list

         II.5.14.5 All Listviews shall have the following methods:

            * __init__()

      II.5.15 All ModuleViews shall satisfy the following:

         II.5.15.1 All RTK modules shall have only one ModuleView.
         II.5.15.2 All ModuleViews shall have the following methods:

            * __init__()
            * on_update()
            * on_edit()
            * _on_row_changed()
            * _on_cell_edited()

         II.5.15.3 An RTK module shall have an associated Moduleview.
         II.5.15.4 Moduleviews shall be a subclass of the gtk.ScrolledWindow().
         II.5.15.5 ModuleViews shall have the attributes summarized in the following table.

            ||   Attribute    ||           Purpose           || Default ||
            ||     Name       ||                             ||  Value  ||
            || treeview       || a gtk.Treeview() to display || Assigned||
            ||                || the flat or hierarchical    ||         ||
            ||                || list of the <MODULE>'s      ||         ||
            ||                || records in the RTK Program  ||         ||
            ||                || database.                   ||         ||
            || tab_label      || a gtk.HBox() containing the || Assigned||
            ||                || following two widgets:      ||         ||
            ||                ||                             ||         ||
            ||                || * image: a gtk.Image() to   ||         ||
            ||                ||   display the <MODULE>'s    ||         ||
            ||                ||   icon in the RTK           ||         ||
            ||                ||   Modulebook'sgtk.Notebook()||         ||
            ||                ||   tab.                      ||         ||
            ||                || * label: a gtk.Label() to   ||         ||
            ||                ||   display the name of the   ||         ||
            ||                ||   <MODULE> in the RTK       ||         ||
            ||                ||   ModuleBook's              ||         ||
            ||                ||   gtk.Notebook().           ||         ||
            || _dtc_data_controller || The data controller used to || Assigned ||
            ||                || communicate with the model. ||         ||

         II.5.15.6 ModuleViews shall be used to display the attributes of each record in the RTK module.  This information can be displayed in one of two ways:

            * Flat lists
            * Hierarchical lists

            II.5.15.6.1 The __init__() method shall satisfy the following:
               II.5.15.7.6.1 The __init__() method shall initialize all private and public instance attributes.
            II.5.15.6.2 The on_select() method shall satisfy the following:
               II.5.15.6.2.1 The on_select() methods shall respond to the 'selected<Module>' message.
            II.5.15.6.3 The on_edit() method shall satisfy the following:
               II.5.15.6.3.1 The on_edit() method shall respond to the 'wvw_edited<Module>' message.
            II.5.15.6.4 The _on_row_changed() method shall satisfy the following:
               II.5.15.6.4.1 The _on_row_changed() method shall publish the 'mvw_selected<Module>' message.
            II.5.15.6.5 The _on_cell_edited() method shall satisfy the following:
               II.5.15.6.5.1  The _on_cell_edited() method shall publish the 'mvw_edited<Module>' message.

      II.5.16 All WorkViews shall satisfy the following:

         II.5.16.1 An RTK module may have zero or more WorkViews.
         II.5.16.2 WorkViews shall be a subclass of the gtk.Notebook().
         II.5.16.3 WorkViews shall have the attributes summarized in the following table.

            ||   Attribute    ||           Purpose           ||    Default     ||
            ||    Name        ||                             ||     Value      ||
            || _dtc_data_controller || The data controller used to ||    Assigned    ||
            ||                || communicate with the model. ||                ||

         II.5.16.4 All Workviews shall have the following methods:

            * __init__()
            * on_select()
            * _on_focus_out()
            * _request_insert()
            * _request_delete()
            * _request_update()

            II.5.16.4.1 The __init__() method shall satisfy the following:
               II.5.16.4.1.1 The __init__() method shall initialize all private and public instance attributes.
            II.5.16.5 The on_select() method shall satisfy the following:
               II.5.16.5.1 The on_select() methods shall subscribe to the 'selected<Module>' message. 
            II.5.16.6 The _on_focus_out() method shall satisfy the following:
               II.5.16.6.1 The _on_focus_out() methods shall publish the 'wvw_edited<Module>' message.
            II.5.16.7 The _request_insert() method shall satisfy the following:
            II.5.16.8 The _request_delete() method shall satisfy the following:
            II.5.16.9 The _request_update() method shall satisfy the following:

   II.6 All RTK database tables shall be represented by a Python class.

      II.6.1 RTK database table classes shall be named RTK<Table>.
      II.6.2 All RTK<Table> classes shall have the following methods:  

         * __init__()
         * get_attributes()
         * set_attributes()

         II.6.2.1 The __init__() method shall satisfy the follwing:
            II.6.2.1.1 The __init__() method shall initialize all private and public instance attributes.
         II.6.2.2 The get_attributes() method shall satisfy the follwing:
            II.6.2.2.2 The get_attributes() method shall return the current value of all database table record fields.
         II.6.2.3 set_attributes() method shall satisfy the follwing:
            II.6.2.3.1 The set_attributes() method shall set the current value of all database record fields except key (primary and foreign) fields.
      II.6.3 In addition to the required methods, a database table class may contain other methods as necessary.  Typically, these would be methods used to manipulate the data stored in the associated database table such as calculations.  These additional methods and functions shall *not* require any input parameters.

== Quality Control ==

III Issue Tracking

   III.1 There shall be an issue tracking system (FRACAS) used to document conditions adverse to quality (CAQ).

      III.1.1 CAQ issue types shall include, at minimum, the following.  Color coding is not required, but should be as listed if used.

         * Bug          (Dark Red)

      III.1.2 CAQ issue status shall include, at minimum, the following.  Color coding is not required, but should be as listed if used.

         * Open         (White)
         * Duplicate    (Grey)
         * Invalid      (Light Blue)
         * WontFix      (Light Red)
         * InProgress   (Dark Purple)
         * InTest       (Dark Cyan)
         * Closed       (Green)

      III.1.3 CAQ issue priorities shall include, at minimum, the following.  Color coding is not required, but should be as listed if used.

         * Blocker      (Dark Red)
         * Major        (Dark Orange)
         * Normal       (Dark Yellow)
         * Minor        (White)

   III.2 Conditions not adverse to quality (CNAQ) should be documented and tracked in the issue tracking system.

      III.2.1 CNAQ issue types shall include, at minimum, the following.  Color coding is not required, but be as listed if used.

         * Enhancement  (Dark Green)
         * Question     (Dark Blue)

      III.2.2 CNAQ issue status shall include, at minimum, the following.  Color coding is not required, but should be as listed if used.

         * Open         (White)
         * InProgress   (Dark Purple)
         * InTest       (Dark Cyan)
         * Closed       (Green)

      III.2.3 CNAQ issue priorities shall include, at minimum, the following.  Color coding is not required, but should be as listed if used.

         * Major        (Dark Orange)
         * Normal       (Dark Yellow)
         * Minor        (White)

IV Coding Conventions

   IV.1 All Python code shall adhere to PEP8 with the following exceptions/caveates.

      IV.1.1 Indentation shall be four (4) spaces.  To accomodate individual developers' coding habits, it is recommended the editor or IDE be configured to replace tabs with spaces on save.
      IV.1.2 Maximum line length should be 79 characters.  Exceptions to this are permissible in the event that breaking a line makes it more unreadable (e.g., a URL).  However, every attempt shall be made to break the line or reduce it to 79 characters.
      IV.1.3 Each Python source file shall contain the following dunders:

         * __author__ = <AUTHOR NAME>
         * __email__ = <AUTHOR EMAIL>
         * __organization__ = 'ReliaQual Associates, LLC'
         * __copyright__ = '2007 - 2017 Andrew "weibullguy" Rowland'

     IV.1.4 Each Python source file that will present textual information to the user shall import **gettext** and assign the gettext() method to the underscore character::
        {{{
           _ = gettext.gettext
        }}}
     IV.1.5 Double quoted strings shall be used for strings that will be displayed to the user during runtime.
     IV.1.6 Double quoted strings shall be wrapped in the gettext() method (using the _).  This allows for eventual, future translations.  For example::

           _label.set_markup("<span weight='bold'>" 
                             + _(u"Revisions") 
                             + "</span>")

     IV.1.7 Single quoted strings shall be used for strings that will *NOT* be displayed to the user during runtime.
     IV.1.8 Single quoted strings shall *NOT* be wrapped in gettext() directives.
     IV.1.10 Single quoted strings may be used for things such as dictionary keys or log entries.  These shall remain in English.
     IV.1.11 When coding a method or function that performs mathematics, it is permissible to violate the naming conventions and name the variables according to their mathematical naming.  For example, the following violates the PEP8 and RTK naming conventions, but is more understandable because it uses accepted mathematical variable names::

            def point_on_line(m, x, b):
                """
                Function to calculate the point on a line given the independent 
                value, the slope of the line, and the y-intercept of the line.

                :param float m: the slope of the line.
                :param float x: the value of the independent variable (x-value)
                                at which to calculate the point on the line.
                :param float b: the y-intercept of the line.
                :returns: the y-value of the point on the line associated with x.
                :rtype: float
                """

                return mx + b

     IV.1.12 Exception names shall be suffixed with Error or Warning depending on the severity of the exception.
     IV.1.13 Global constants shall be prefixed by RTK_ and shall be all CAPITALS.
     IV.1.14 Local constants and variable names, public and private, shall be prefixed by the type:

        * dic_ to indicate a dictionary (dic_revision)
        * dtc_ to indicate an RTK <MODULE> data controller (dtc_revision)
        * dtm_ to indicate an RTK <MODULE> data model (dtm_revision)
        * lst_ to indicate a list (_lst_handler_id)

     IV.1.15 Private constants and variable shall be prepended with the underscore (_) and this underscore shall precede the above prefixes (e.g., _dic_private_var).
     IV.1.16 Scalar types (integer, float, string) do not require prefixes.
     IV.1.17 The top-level data controller shall be named _mdc_RTK or mdc_RTK in all instances to distiguish it as the master data controller.
     IV.1.18 Names for Graphical User Interface (GUI) widgets that will be used for input/output interaction with the user shall be prefixed to indicate the type of widget:

        * cmb_ to indicate a gtk.ComboBox() (cmb_requirement_type)
        * lbk_ to indicate the RTK ListBook (lbk_RTK)
        * lbl_ to indicate a gtk.Label() (lbl_hr_model)
        * lvw_ to indicate a Listview (lvw_revision)
        * mbk_ to indicate the RTK ModuleBook (mbk_RTK)
        * mnu_ to indicate a gtk.MenuItem()
        * mvw_ to indicate a Moduleview (mvw_revision)
        * nbk_ to indicate a gtk.Notebook() (nbk_revision)
        * pbr_ to indicate a gtkProgressbar() (pbr_revision)
        * sbr_ to indicate a gtk.Statusbar() (sbr_revision)
        * scw_ to indicate a gtk.ScrolledWindow() (scw_revision)
        * tbr_ to indicate a gtk.Toolbar() (tbr_revision)
        * tvw_ to indicate a gtk.Treeview() (tvw_revision)
        * txt_ to indicate a gtk.Entry() Or gtk.TextView() (txt_revision_name)
        * wbk_ to indicate the RTK WorkBook (wbk_RTK)
        * wvw_ to indicate a Workview (wvw_revision)

     IV.1.19 Names for GUI widgets that will *NOT* be used for input/output interaction with the user shall be private and simply indicate the type of widget:

        * _cell to indicate a gtk.CellRenderer()
        * _hbox to indicate a gtk.HBox()
        * _image to indicate a gtk.Image()
        * _label to indicate a gtk.Label()
        * _vbox to indicate a gtk.VBox()

     IV.1.20 An *Enhancement* type issue shall be submitted to document and track the resolution of coding or naming convention violations if the problem isn't fixed immediately.

   IV.2 All Python docstrings shall adhere to PEP257.

V Software Testing

   V.1 Testing shall include the following types of tests as appropriate:

      * Lint checking
      * Code review
      * Unit tests
      * Integration tests
      * Functional tests
      * Acceptance tests

   V.2 Testing shall include coverage metrics.

      V.2.1 Branch coverage shall be included in the coverage metrics.
      V.2.2 All classes shall achieve greater than 90% coverage.
