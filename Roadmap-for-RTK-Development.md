The RTK Project uses [semantic versioning](http://semver.org/); that is, an RTK
version follows the pattern:

    MAJOR.MINOR.PATCH

The RTK release cycle is based on calendar quarters with a minor release planned for each quarter.  Major releases will be timed to take the place of a minor release.  Patch releases occur when they are needed.  Releases are scheduled to 
occur on the last Friday of the quarter with the exception of patch releases which will occur as soon as the release is ready. Thus, the following would be a reasonable release schedule:

    September 28, 2018 - Release 1.0.0
    December 28, 2018 - Release 1.1.0
    March 29, 2019 - Release 1.2.0
    June 28, 2019 - Release 1.3.0

However, RTK development is being undertaken by a "one man band" and that one man has a full time job and full time social life, so these dates are likely to slip.

The following sections describe the current content planned for each release.  The planned functionality for each release could change based on user feedback.  The master branch is, essentially, a prototype.  In other words, there's a lot of spaghetti (and a few meatballs) in there.  Most of the 1.0.0 through 1.3.0 releases is refactoring and cleaning up the code base.  New functionality is marked with (New!) and functionality that has already been refactored is marked by (In Test).  Release 1.4.0 and beyond should be all new functionality.  The schedule outlined below is determined in large part by the nature of the reliability consulting work I do through [ReliaQual Associates, LLC](http://www.reliaqual.com/).

# Release 1.0.0

***

In it's present state, RTK is considered alpha software.  GitHub projects are 
created for each major or minor release.  The first public release is 1.0.0; see 
the [Release 1.0.0 Project](https://github.com/weibullguy/rtk/projects).

This first public release will provide the following functionality:

* Revision Module (In Test)
    * Failure definitions to use throughout the product's lifecycle
    * Usage profile definition
        * Mission
        * Mission phase
        * Environmental conditions expected during each mission phase
* Function Module (In Test)
    * Functional decomposition
    * Functional FMEA
        * Functional failure modes
        * Existing controls, if any, to minimize likelihood or consequence of failure mode
        * Required actions, if any, to minimize likelihood or consequence of failure mode
    * Reliability analysis of system functions
    * Function/Hardware matrix; which hardware items implement each function
    * Function/Software matrix; which software items implement each function
    * Function/Development Testing matrix; which developmental test will verify each function
* Requirements Module (In Test)
    * Stakeholder input prioritization
    * Requirement development
    * Analysis of requirement for clarity, completeness, consistency, and verifiability
* Hardware Module
    * Reliability allocation \& apportionment (In Test)
        * Equal apportionment
        * AGREE apportionment
        * ARINC apportionment
        * Feasibility of Objectives
    * Hazards analysis (In Test)
    * Hardware reliability predictions using various methods (In Test)
        * Similar item analysis
        * MIL-HDBK-217F parts count
        * MIL-HDBK-217F parts stress
    * (D)FMEA/FMECA
        * RPN
        * MIL-STD-1629A, Task 102
    * Physics of failure analysis (In Test)
        * Used for input for ALT design (future feature)
        * Used for input for robust design analysis (future feature)
* Validation Module (In Test)
    * Task description
    * Task acceptance value(s)
    * Task time
    * Task cost
    * Overall validation plan time/cost estimates

## Release 1.1.0

Release 1.1.0 is planning to add the following functionality:

* Hardware Module
    * Hardware reliability predictions using various methods
        * MIL-HDBK-217F Notice 1 and Notice 2 parts count (these update the base MIL-HDBK-217F analysis)
        * MIL-HDBK-217F Notice 1 and Notice 2 parts stress (these update the base MIL-HDBK-217F analysis)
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

## Release 1.2.0

Release 1.2.0 is planning to add the following functionality:

* Test Module
    * Reliability Growth Testing
        * Planning
        * Feasibility
        * Assessment
    * Reliability Demonstration/Qualification Test (RDT/RQT) (New!)
        * Planning
        * Feasibility
        * Assessment
* Incidents Module
    * Incident description
    * Incident chargeability
    * Incident analysis
    * Corrective action tracking

## Release 1.3.0

Release 1.3.0 is planning to add the following functionality:

* Software Module
    * Risk analysis
    * Test planning
        * Identify most appropriate test techniques
        * Based on risk, budget, or schedule
    * Reliability estimation
* Test Module
    * Environmental Stress Screening (ESS) (New!)
        * Planning
        * Feasibility
        * Assessment

## Release 1.4.0

Release 1.4.0 is planning to add the following functionality:

* Hardware Module
    * Reliability Prediction
        * NSWC-11 (New!)
* Survival Analysis Module
    * Parametric Methods (New!)
        * WeiBayes
    * One- and two-sided confidence bounds
        * Bootstrap (New!)
* Test Module
    * Accelerated Life Test (ALT) (New!)
        * Planning
        * Feasibility
        * Assessment
    * Highly Accelerated Lift Test/Highly Accelerated Stress Screening (HALT/HASS) (New!)
        * Planning
        * Feasibility
        * Assessment

## Release 1.5.0

Release 1.5.0 is planning to add the following functionality:

* Hardware Module
    * PFMEA (New!)
* Test Module
    * Production Reliability Assessment Test (PRAT) (New!)
        * Planning
        * Feasibility
        * Assessment

## Release 1.6.0

Release 1.6.0 is planning to add the following functionality:

* RTK
    * MySQL/MariaDB support
* Cost Analysis Module (NEW!)
    * Internal rate of return (IRR)
    * Net present value (NPV)
    * Future value (FV)
    * Payback
* Hardware Module
    * Reliability Centered Maintenance (RCM) (New!)
    * Robust design (New!)

# Release 2.0.0

***

Release 2.0.0, the first major upgrade, currently has no scheduled release date.  The planned additions for release 2.0.0 are primarily graphical analyses.  These include:

* RTK
    * Single Window Interface (SWI)
    * Add Python 3 support
    * Add PyGObject support
* Requirements module
    * House of Quality
* Hardware Module
    * Reliability block diagrams (RBD)
    * Fault tree analysis (FTA)
    * Markov analysis

Reliability block diagrams and fault tree analysis are the top priority graphical analyses.  Others will be included as time permits or will be added in subsequent releases.

## Beyond Release 2.0.0

Longer term plans:

* Possibly provide (or transition to a new) GUI's for different toolkits.
    * Qt
    * wxWidgets
* Additional database support.
    * Postgresql
    * Oracle
    * SQL Server
    * HDF5