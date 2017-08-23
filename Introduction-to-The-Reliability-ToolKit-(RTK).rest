The Reliability ToolKit (RTK) is an application to assist in the planning,
documentation, and performance of reliability, availability, maintainability,
and safety (RAMS) analyses.  Similar proprietary applications include `PTC's
Winchill Product Risk and Reliability <https://www.ptc.com/en/product-lifecycle-management/windchill/product-risk-and-reliability>`_
and `ReliaSoft's Synthesis Tools <http://www.reliasoft.com/products.htm>`_.

RTK is intended to be used to assist in managing a development program from 
cradle to grave.  An RTK file (in actuality a database) is properly referred 
to as a RTK Program (historically, RTK Project).

.. _module_list:
RTK operates on the concept of modules where each module "compartmentalizes"
different aspects of an engineering development program.  Currently there are
nine (9) RTK modules.  These are:

    #. Revision
    #. Function
    #. Requirement
    #. Hardware
    #. Software
    #. Testing
    #. Validation
    #. Incident
    #. Survival

Each of these modules and how to use them is discussed in detail in the RTK 
user documentation.  In the remainder of this document, when <MODULE>, 
<Module>, or <module> is used, these would be replaced by the name of the RTK
module in the actual source code.  For example:

    * <MODULE> would be replaced by REVISION (<MODULE> -> REVISION)
    * <Module> would be replaced by Revision 
      ('selected<Module>' -> 'selectedRevision').
    * <module> would be replaced by revision (_dtc_<module> -> _dtc_revision)

A brief description of the RTK modules follows.

Revision
-------------------------------------------------------------------------------
The Revision module provides the "umbrella" under which all other modules are
collected.  As such, every RTK Program must have at least one revision.  In
fact, the Revision module is the only required RTK module.

**Revision** may not be the vernacular for a particular industry.  A revision 
could be a model year, a variant, a configuration, or any other term used to 
represent a baseline system (Revision 0) and it's subsequent variations over 
time.  Some examples of how the revision concept might be used for different 
systems are shown in the table below.

+----------------------+------------------------------+
|        System        |                              |
|     (RTK Program)    |  Revision                    |
+======================+==============================+
| F150                 | * Model Year 2010            |
|                      | * Model Year 2011            |
|                      | * Model Year 2012            |
|                      | * et cetera                  |
+----------------------+------------------------------+
| Stryker Combat       | * Infantry Carrier Vehicle   |
| Vehicle              | * Mobile Gun System          |
|                      | * Commander's Vehicle        |
|                      | * Medical Evacuation Vehicle |
|                      | * et cetera                  |
+----------------------+------------------------------+
| ROG Maximus          | * Hero                       |
| Motherboard          | * Formula                    |
|                      | * Code                       |
|                      | * Alpha                      |
+----------------------+------------------------------+
| Linux Kernel         | * 2.6.2                      |
|                      | * 2.6.4                      |
|                      | * 2.6.6                      |
|                      | * et cetera                  |
+----------------------+------------------------------+

Thus, Ford could have a single RTK Program database for the F150 with one
revision for each model year.  Conversely, Ford could choose to have a separate
RTK Program database for each model year with a single revision.  There are a 
number of options for organizing the different variations in a product.  The
key concept, regardless of how one chooses to organize, is that the remaining
modules' content is specific to the Revision those modules are associated with.

Function
-------------------------------------------------------------------------------
The Function module is not required for a RTK Program.  If used, the Function
module describes the required functionality of the system under development.
Functions are qualitative engineering statements of what the system under 
development is supposed to do.

Requirement
-------------------------------------------------------------------------------
The Requirement module is not required for a RTK Program.  If used, the 
Requirement module documents and analyzes the requirements and specifications 
for the system under development.  Unlike Functions, Requirements and Specifications
are quantitative engineering statements of what the system under development is 
supposed to do and the bounds it must operate in when doing those things.

Hardware
-------------------------------------------------------------------------------
The Hardware module is not required for a RTK Program.  If used, the Hardware
module documents 

Software
-------------------------------------------------------------------------------
The Software module is not required for a RTK Program.

Testing
-------------------------------------------------------------------------------
The Testing module is not required for a RTK Program.

Validation
-------------------------------------------------------------------------------
The Validation module is not required for a RTK Program.

Incident
-------------------------------------------------------------------------------
The Incident module is not required for a RTK Program.

Survival
-------------------------------------------------------------------------------
The Survival module is not required for a RTK Program.


*******************************************************************************
A Brief History of RTK
*******************************************************************************

The author and copyright holder of RTK, Doyle Rowland, is a practicing 
Reliability and Safety Engineer.  He has 20+ years of experience operating,
maintaining, and designing complex, highly reliable systems.  Mr. Rowland's 
short resume follows:

    * Job Experience:
        * 1990 - 1996: Reactor Operator in the United States Navy.  Served 
                       aboard the U.S.S. Phoenix, SSN-702 
        * 1996 - 1999: Electrical Technician at Graphics Packaging, Inc.
        * 1999 - 2008: Systems Engineer at Donald. C. Cook Nuclear Plant
        * 2008 - 2010: Reliability and Safety Engineer at General Electric 
                       Aviation
        * 2010 - 2011: Reliability and Safety Engineer at General Dynamics Land
                       Systems
        * 2011 - Present: Consulting Reliability and Safety Engineer
    * Education:
        * 1996 - 1999: Bachelor of Science, Electrical Engineering
        * 2004 - 2006: Master of Science, Statistics

In his roles as Systems, Reliability, and Safety Engineer, Mr. Rowland has 
used the PTC and ReliaSoft tools.  While these tools support the majority of 
RAMS analyses, they have two shortcomings.  First, not all analyses are 
supported.  Unsupported analyses are, therefore, typically performed using
spreadsheets.  Second, none of the proprietary applications are available for
Linux.

It was the first problem that gave genesis to RTK.  Mr. Rowland is a believer
that engineering by spreadsheets and presentations is sloppy and error-prone.
See page 191 of the `Columbia Accident Investigation Board Final Report 
<http://s3.amazonaws.com/akamai.netstorage/anon.nasa-global/CAIB/CAIB_medres_full.pdf>`_
for a discussion of engineering by viewgrpahs.  While spreadsheets are easy to 
use, they are the incorrect tool for storing data; data should be stored in a 
database.  To address this problem, Mr. Rowland began creating databases and 
user-interfaces to perform the analyses typically performed with spreadsheets.

Because Mr. Rowland is an avid Linux user, he created these database solutions
on Linux, porting them to Windows as necessary.  After a couple of years 
creating these applets, Mr. Rowland combined them together into a single 
application with a single database.  In the process of combining these applets,
Mr. Rowland realized he could add the other analyses provided by the 
proprietary applications and the result would be a RAMS toolkit that ran on
Linux.  Thus, problem two would be solved.

That was 2007 and Mr. Rowland has been banging away at his keyboard ever since.
By no means a Pythonista, Mr. Rowland is continually learning more about 
software development and programming, improving the RTK codebase as he gets 
smarter.


*******************************************************************************
Requirements
*******************************************************************************

To use RTK, the following Python packages must be installed and available in 
your PYTHON_PATH:

    * lifelines
    * lxml
    * matplotlib==1.4.3
    * numpy
    * pandas
    * pygtk
    * pypubsub==3.3.0
    * scipy
    * sqlalchemy
    * sqlalchemy_utils
    * statsmodels
    * treelib
    * xlrd
    * xlwt

See requirements.txt in the root directory for the most up to date list of 
required packages.

*******************************************************************************
Roadmap for RTK
*******************************************************************************

Release 1.0.0
===============================================================================

In it's present state, RTK is considered beta software.  Release 1.0.0 is
currently scheduled for release on January 1, 2018.  This first public release
will provide the following functionality:

    * Function Module
        * Functional decomposition
        * Functional FMEA
        * Reliability analysis of system functions
        * Hardware/Function matrix
        * Software/Function matrix
        * Development Testing/Function matrix
    * Requirements Module
        * Stakeholder input prioritization
        * Requirement development
        * Analysis of requirement for clarity, completeness, consistency, and
          verifiability
    * Hardware Module
        * Reliability allocation
            * Equal apportionment
            * AGREE apportionment
            * ARINC apportionment
            * Feasibility of Objectives
        * Hazards analysis
        * Hardware reliability predictions using various methods
            * Similar item analysis
            * MIL-HDBK-217FN2 parts count
            * MIL-HDBK-217FN2 parts stress
            * NSWC-11
        * (D)FMEA/FMECA
            * RPN
            * MIL-STD-1629A, Task 102
        * Physics of failure analysis
    * Software Module
        * Risk analysis
        * Test planning
        * Reliability estimation
    * Test Module
        * Reliability growth
            * Planning
            * Feasibility
            * Assessment
    * Validation Module
        * Task description
        * Task acceptance value(s)
        * Task time
        * Task cost
        * Overall validation plan time/cost estimates
    * Incidents Module
        * Incident description
        * Incident chargeability
        * Incident analysis
        * Corrective action tracking
    * Survival Analysis Module
        * Non-Parametric Methods
            * Kaplan-Meier (product limit)
            * Mean Cumulative Function (MCF)
        * Parametric Methods
            * NHPP - Power Law
            * NHPP - LogLinear
            * Exponential
            * LogNormal
            * Normal
            * Weibull
        * Fitting Methods
            * Maximum Likelihood Estimates
            * Regression
        * One- and two-sided confidence bounds
            * Crow (NHPP only)
            * Duane (NHPP only)
            * Fisher Matrix
            * Likelihood

Release 1.1.0
===============================================================================

Release 1.1.0, currently scheduled for April 1, 2018, will add the following
functionality:

    * RTK
        * MySQL/MariaDB support
    * Hardware Module
        * Reliability Centered Maintenance (RCM)

Release 1.2.0
===============================================================================

Release 1.2.0, currently scheduled for July 1, 2018, will add the following
functionality:

    * Test Module
        * Accelerated Life Test (ALT)
            * Planning
            * Feasibility
            * Assessment
    * Survival Analysis Module
        * Parametric Methods
            * WeiBayes
        * One- and two-sided confidence bounds
            * Bootstrap

Release 1.3.0
===============================================================================

Release 1.3.0, currently scheduled for October 1, 2018, will add the following
functionality:

    * Hardware Module
        * PFMEA
    * Test Module
        * Environmental Stress Screening (ESS)
            * Planning
            * Feasibility
            * Assessment

Release 1.4.0
===============================================================================

Release 1.4.0, currently scheduled for January 1, 2019, will add the following
functionality:

    * Test Module
        * Highly Accelerated Lift Test/Highly Accelerated Stress Screening 
          (HALT/HASS)
            * Planning
            * Feasibility
            * Assessment

Release 1.5.0
===============================================================================

Release 1.5.0, currently scheduled for April 1, 2019, will add the following
functionality:

    * Test Module
        * Reliability Demonstration/Qualification Test (RDT/RQT)
            * Planning
            * Feasibility
            * Assessment
        * Production Reliability Assessment Test (PRAT)
            * Planning
            * Feasibility
            * Assessment

Release 1.6.0
===============================================================================

Release 1.6.0, currently scheduled for July 1, 2019, will add the following
functionality:

    * Cost Analysis Module (NEW!)
        * Internal rate of return (IRR)
        * Net present value (NPV)
        * Future value (FV)
        * Payback
    * Hardware Module
        * Robust design

Release 2.0.0
===============================================================================

Release 2.0.0, the first major upgrade, currently has no scheduled release 
date.  The planned additions for release 2.0.0 are graphical analyses.  These
include:

    * RTK
        * Single Window Interface (SWI)
    * Requirements module
        * House of Quality
    * Hardware Module
        * Reliability block diagrams (RBD)
        * Fault tree analysis (FTA)
        * Markov analysis

Reliability block diagrams and fault tree analysis are the top priority 
graphical analyses.  Others will be included as time permits or will be added
in subsequent releases.

Beyond Release 2.0.0
===============================================================================

Longer term 

    * Provide GUI's for different toolkits.
        * Qt
        * wxWidgets
    * Additional database support.
        * Postgresql
        * Oracle
        * SQL Server
        * HDF5
