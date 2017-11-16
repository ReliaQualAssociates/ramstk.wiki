The Reliability ToolKit (RTK) is an application to assist in the planning, documentation, and performance of reliability, availability, maintainability, and safety (RAMS) analyses.  Similar proprietary applications include [PTC's Windchill Product Risk and Reliability](https://www.ptc.com/en/product-lifecycle-management/windchill/product-risk-and-reliability)
and [ReliaSoft's Synthesis Tools](http://www.reliasoft.com/products.htm).

RTK is intended to be used to assist in managing a development program from cradle to grave.  An RTK file (in actuality a database) is properly referred to as a RTK Program (historically, RTK Project).

RTK operates on the concept of modules where each module "compartmentalizes" different aspects of an engineering development program.  Currently there are nine (9) RTK modules.  These are:

    1. Revision
    2. Function
    3. Requirement
    4. Hardware
    5. Software
    6. Testing
    7. Validation
    8. Incident
    9. Survival

Each of these modules and how to use them is discussed in detail in the RTK user documentation.  In the remainder of this document, when \<MODULE\>, \<Module\>, or \<module\> is used, these would be replaced by the name of the RTK module in the actual source code.  For example:

   * \<MODULE\> would be replaced by REVISION (\<MODULE\> -> REVISION)
   * \<Module\> would be replaced by Revision 
     ('selected\<Module\>' -> 'selectedRevision').
   * \<module\> would be replaced by revision (\_dtc_\<module\> -> \_dtc_revision)

A brief description of the RTK modules follows.

## Revision
The Revision module provides the "umbrella" under which all other modules are collected.  As such, every RTK Program must have at least one revision.  In fact, the Revision module is the only required RTK module.

**Revision** may not be the vernacular for a particular industry.  A revision could be a model year, a variant, a configuration, or any other term used to represent a baseline system (Revision 0) and it's subsequent variations over 
time.  Some examples of how the revision concept might be used for different systems are shown below.

   * F150
      * Model Year 2010
      * Model Year 2011
      * Model Year 2012
      * et cetera
   * Stryker Combat Vehicle
      * Infantry Carrier Vehicle
      * Mobile Gun System
      * Commander's Vehicle
      * Medical Evacuation Vehicle
      * et cetera
   * ROG Maximus Motherboard
      * Hero
      * Formula
      * Code
      * Alpha
   * Linux Kernel
      * 2.6.2
      * 2.6.4
      * 2.6.6
      * et cetera

Thus, Ford could have a single RTK Program database for the F150 with one revision for each model year.  Conversely, Ford could choose to have a separate RTK Program database for each model year with a single revision.  There are a number of options for organizing the different variations in a product.  The key concept, regardless of how one chooses to organize, is that the remaining modules' content is specific to the Revision those modules are associated with.

## Function
The Function module is not required for an RTK Program.  If used, the Function module describes the required functionality of the system under development.  Functions are qualitative engineering statements of what the system under development is supposed to do.

Functions can be decomposed into sub-functions.  These sub-functions would be those required to ensure the top-level, parent function is successful.  Sub-functions can be further decomposed.  For example:

    Function --> Provide system pressure control.
        Sub-Function --> Maintain system pressure <= 1200 psig.
            Sub-Sub-Function --> Relieve pressure at 1150 psig.
            Sub-Sub-Function --> Vent pressure at 1050 psig.
        Sub-Function --> Maintain system pressure > 250 psig.

In the Function module, matrices are provided to show the hardware and software item(s) that are required to accomplish each function, sub-function, etc.  There is also a matrix showing the validation test(s) that demonstrate the design accomplishes each function.

In each matrix, the Functions are listed in the rows while the cross-reference module is listed in the columns.  This results in an M x N grid.  Each cell in the grid will contain either a blank, a 'P', or a 'C'.  The blank indicates the column item has no role in accomplishing the Function.  The 'P' indicates the column item is partially responsible for accomplishing the Function and the 'C' indicates complete responsibility.

For example, the matrix below shows that HW 1 and HW 2 each partially accomplish the first function, HW1 completely accomplishes pressure relief while HW2 completely accomlishes pressure venting.  The two hardware items play no role in accomplishing the other functions.

                                          | HW 1 | HW 2 |
    --------------------------------------+-------------+
    Provide system pressure control       |  P   |  P   |
    --------------------------------------+-------------+
    Maintain system pressure <= 1200 psig |      |      |
    --------------------------------------+-------------+
    Relieve pressure at 1150 psig         |      |  C   |
    --------------------------------------+-------------+
    Vent pressure at 1050 psig            |  C   |      |
    --------------------------------------+-------------+
    Maintain system pressure > 250 psig   |      |      |
    --------------------------------------+-------------+

## Requirement
The Requirement module is not required for an RTK Program.  If used, the Requirement module documents and analyzes the requirements and specifications for the system under development.  Unlike Functions, Requirements and Specifications are quantitative engineering statements of what the system under development is supposed to do and the bounds it must operate within when doing those things.

Requirements and specifications are typically derived from stakeholder (customer) inputs.  This should include external as well as internal stakeholder (customers).  The Requirement module included the capability of capturing stakeholder inputs, prioritizing those inputs, and ultimately developing an engineering requirement or specification.

Within the Requirement module, it is possible to link the requirement or specification to the verification and validation (V\&V) task that will ensure the final design satisfies the requirement or specification.  Since stakeholder inputs can be linked to the engineering requirement or specification, it is possible to identify the V\&V task that ensures a particular stakeholder input is met by the final design.

## Hardware
The Hardware module is not required for an RTK Program.  If used, the Hardware module documents the structure of the system being analyzed Similar to the Function module, the Hardware module provides a hierarchical listing of hardware items comprising the system under development.  This format is commonly referred to as a Bill of Materials (BoM).  The hierarchy understood by RTK is as follows:

    System
        Sub-System
            Assembly
                Sub-Assembly
                    Module
                        Part (component)

The Hardware module also documents various analyses associated with hardware reliability.  Currently supported analyses are:

    * Reliability Allocation \& Apportionment
    * Hazards Analysis
    * Reliability Assessments (Predictions)
      * MIL-HDBK-217F, Notice 2 Parts Count
      * MIL-HDBK-217F, Notice 2 Part Stress
      * NSWC-11
      * User-defined MTBF or failure rate
      * Statistical distributions
    * Failure Mode, Effects, and Criticality Analysis
      * MIL-STD-1629A, Task 102 criticality
      * Risk Priority Number (RPN)
    * Damage Modeling/Physics of Failure

In addition to these analyses, the Hardware module also captures other information related to the hardware in the system.  For example, manufacturer, part numbers, national stock numbers, etc.

In addition to these analyses, the Hardware module also captures other information related to the hardware in the system.  For example, manufacturer, part numbers, national stock numbers, etc.

## Software
The Software module is not required for a RTK Program.  If used, the Software module documents the structure of the system being analyzed (i.e., engineering BoM) as well as various analyses associated with software quality.  The current analyses are those documented in \<ADD REPORT REFERENCE\>.

## Testing
The Testing module is not required for a RTK Program.  If used, the Testing module allows for planning and assessment of various types of tests typically performed during product development.  Currently, the Testing module supports the following tests:

   * Reliability Growth Test
      * Duane
      * Crow-AMSAA
      * Crow Extended
      * SPLAN
      * SSPLAN

## Validation
The Validation module is not required for a RTK Program.  If used, the Validation module provides support for planning the analysis and testing tasks used to validate the design satisfies the requirements.  Once the validation program is planned, progress can be tracked in the Validation module.

## Incident
The Incident module is not required for a RTK Program.  If used, the Incident module provides the ability to report failures, document the analysis of the failure, and develop/document corrective actions.  These failure do not have to be limited to hardware and software failures that occur during development or testing.  The Incident module is open-ended enough to allow any condition adverse to quality (e.g., drawing errors, technical manual errors, requirement errors, design process weaknesses, etc.) to be documented, analyzed, and corrected.  The Incident module is intended to capture problems for a system from "cradle to grave."

## Survival
The Survival module is not required for a RTK Program.  If used, the Survival module supports statistical analysis of failure data (or any data set that has the characteristics of failure data).  Survival analysis is the more generic term used by statisticians to describe what engineers often refer to as Weibull or warranty analysis.  Currently the Survival module supports the following analyses:

   * Non-Parametric
      * Kaplan-Meier or product limit
      * Mean Cumulative Function (MCF)
   * Parametric
      * Exponential
      * Gaussian (Normal)
      * Lognormal
      * NHPP - Power Law
      * NHPP - Loglinear
      * Weibull
   * Confidence Bounds
      * One-sided (upper and lower)
      * Two-sided
      * Fisher matrix
      * Likelihood ratio

In addition to providing point estimates, bounds, and explanatory plots, the Survival model provides various statistical measures of goodness of fit.

# A Brief History of RTK

The author and copyright holder of RTK, Doyle Andrew Rowland, is a practicing Reliability and Safety Engineer.  He has 20+ years of experience operating, maintaining, and designing complex, highly reliable systems.  Mr. Rowland's short resume follows:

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

In his roles as Systems, Reliability, and Safety Engineer, Mr. Rowland has used the PTC and ReliaSoft tools.  While these tools are great tools and support the majority of RAMS analyses, they have two "shortcomings."  First, not all analyses are supported.  Unsupported analyses are, therefore, typically performed using spreadsheets.  Second, none of the proprietary applications are available for Linux.

It was the first problem that gave genesis to RTK.  Mr. Rowland is a believer that engineering by spreadsheets and presentations is sloppy and error-prone.  See page 191 of the [Columbia Accident Investigation Board Final Report](http://s3.amazonaws.com/akamai.netstorage/anon.nasa-global/CAIB/CAIB_medres_full.pdf) for a discussion of engineering by viewgraphs.  While spreadsheets are easy to use, they are the incorrect tool for storing data; data should be stored in a 
database.  To address this problem, Mr. Rowland began creating databases and user-interfaces to perform the analyses typically performed with spreadsheets.

Because Mr. Rowland is an avid Linux user, he created these database solutions on Linux, porting them to Windows as necessary.  After a couple of years creating these applets, Mr. Rowland combined them together into a single application with a single database.  In the process of combining these applets, Mr. Rowland realized he could add the other analyses provided by the proprietary applications and the result would be a RAMS toolkit that ran on Linux.  Thus, problem two would be solved.

That was 2007 and Mr. Rowland has been banging away at his keyboard ever since.  By no means a Pythonista, Mr. Rowland is continually learning more about software development and programming, improving the RTK codebase as he gets smarter.

# RTK Requirements
To install and use RTK, the following Python packages must be installed and available in your PYTHONPATH:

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

See requirements.txt in the root directory for the most up to date list of required packages.