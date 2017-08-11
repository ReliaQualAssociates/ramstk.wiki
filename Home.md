Welcome to the rtk wiki!

###############################################################################
Part 1: Introduction to The Reliability ToolKit (RTK)
###############################################################################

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