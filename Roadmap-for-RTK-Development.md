# Roadmap for RTK

***

The RTK Project uses [semantic versioning](http://semver.org/); that is, an RTK
version follows the pattern:

    MAJOR.MINOR.PATCH

The RTK release cycle is based on calendar quarters with a minor release planned
for each quarter.  Major releases will be timed to take the place of a minor
release.  Patch releases occur when they are needed.  Releases are scheduled to 
occur on the last Friday of the quarter with the exception of patch releases which
will occur as soon as the release is ready. Thus, for 2018, the following would be 
a reasonable release schedule:

    March 30, 2018 - Release 1.0.0
    June 29, 2018 - Release 1.1.0
    September 31, 2018 - Release 1.2.0
    December 31, 2018 - Release 1.3.0

The following sections describe the current content planned for each release.  With 
the exception of release 1.0.0, the planned functionality for each release is likely
to change based on user feedback.

## Release 1.0.0

***

In it's present state, RTK is considered alpha software.  GitHub projects are 
created for each major or minor release.  The first public release is 1.0.0; see 
the Release 1.0.0 Project for the currently scheduled date for Release 1.0.0.  
This first public release will provide the following functionality:

    * Revision Module
        * Failure definitions to use throughout the product's lifecycle
        * Usage profile definition
            * Mission
            * Mission phase
            * Environmental conditions expected during each mission phase
    * Function Module
        * Functional decomposition
        * Functional FMEA
            * Functional failure modes
            * Existing controls, if any, to minimize likelihood or consequence of failure mode
            * Required actions, if any, to minimize likelihood or consequence of failure mode
        * Reliability analysis of system functions
        * Function/Hardware matrix; which hardware items implement each function
        * Function/Software matrix; which software items implement each function
        * Function/Development Testing matrix; which developmental test will verify each function
    * Requirements Module
        * Stakeholder input prioritization
        * Requirement development
        * Analysis of requirement for clarity, completeness, consistency, and verifiability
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
            * Used for input for ALT design
            * Used for input for robust design analysis (future feature)
    * Software Module
        * Risk analysis
        * Test planning
            * Identify most appropriate test techniques
            * Based on risk, budget, or schedule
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

### Release 1.1.0

Release 1.1.0 is planning to add the following functionality:

    * RTK
        * MySQL/MariaDB support
    * Hardware Module
        * Reliability Centered Maintenance (RCM)

### Release 1.2.0

Release 1.2.0 is planning to add the following functionality:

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

### Release 1.3.0

Release 1.3.0 is planning to add the following functionality:

    * Hardware Module
        * PFMEA
    * Test Module
        * Environmental Stress Screening (ESS)
            * Planning
            * Feasibility
            * Assessment

### Release 1.4.0

Release 1.4.0 is planning to add the following functionality:

    * Test Module
        * Highly Accelerated Lift Test/Highly Accelerated Stress Screening 
          (HALT/HASS)
            * Planning
            * Feasibility
            * Assessment

### Release 1.5.0

Release 1.5.0 is planning to add the following functionality:

    * Test Module
        * Reliability Demonstration/Qualification Test (RDT/RQT)
            * Planning
            * Feasibility
            * Assessment
        * Production Reliability Assessment Test (PRAT)
            * Planning
            * Feasibility
            * Assessment

### Release 1.6.0

Release 1.6.0 is planning to add the following functionality:

    * Cost Analysis Module (NEW!)
        * Internal rate of return (IRR)
        * Net present value (NPV)
        * Future value (FV)
        * Payback
    * Hardware Module
        * Robust design

## Release 2.0.0

***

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

### Beyond Release 2.0.0

Longer term 

    * Provide GUI's for different toolkits.
        * Qt
        * wxWidgets
    * Additional database support.
        * Postgresql
        * Oracle
        * SQL Server
        * HDF5