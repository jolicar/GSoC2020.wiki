# Project Index
- [Project Information](#project-information)
  * [Basic info](#basic-info)
  * [Brief description](#brief-description)
  * [State of software BEFORE GSoC](#state-of-software-before-gsoc)
  * [The addition that your project will bring to the software](#the-addition-that-your-project-will-bring-to-the-software)
  * [gvSIG Topology Framework](#gvsig-topology-framework)
    + [Topology Rules to develop](#topology-rules-to-develop)
  * [Final work](#final-work)

- [Timeline](#timeline)
  * [Community Bonding,  *May 04, 2020 - May 31, 2020*](#community-bonding--may-04-2020---may-31-2020)
  * [Coding time,  *June 01, 2020 – August 24, 2020*](#coding-time--june-01-2020--august-24-2020)
    + [*Week 1, June 01, 2020 – June 07, 2020*](#week-1-june-01-2020--june-07-2020)
    + [*Week 2, June 08, 2020 – June 14, 2020*](#week-2-june-08-2020--june-14-2020)
    + [*Week 3, June 15, 2020 – June 21, 2020*](#week-3-june-15-2020--june-21-2020)
    + [*Week 4, June 22, 2020 – June 28, 2020*](#week-4-june-22-2020--june-28-2020)
    + [*Week 5, June 29, 2020 – July 05, 2020*](#week-5-june-29-2020--july-05-2020)
    + [*Week 6, July 06, 2020 – July 12, 2020*](#week-6-july-06-2020--july-12-2020)
    + [*Week 7, July 13, 2020 – July 19, 2020*](#week-7-july-13-2020--july-19-2020)
    + [*Week 8, July 20, 2020 – July 26, 2020*](#week-8-july-20-2020--july-26-2020)
    + [*Week 9, July 27, 2020 – August 02, 2020*](#week-9-july-27-2020--august-02-2020)
    + [*Week 10, August 03, 2020 – August 09, 2020*](#week-10-august-03-2020--august-09-2020)
    + [*Week 11, August 10, 2020 – August 16, 2020*](#week-11-august-10-2020--august-16-2020)
    + [*Week 12, August 17, 2020 – August 23, 2020*](#week-12-august-17-2020--august-23-2020)
  * [Submit time,  *August 24, 2020 – August 31, 2020*](#submit-time-august-24-2020---august-31-2020)

# Project Information

## Basic info
**Title:** [New rules for the Topology Framework in gvSIG Desktop](https://summerofcode.withgoogle.com/projects/#6740612038000640)

**Software:** gvSIG Desktop

**Student:** [José Olivas Carriquí](https://github.com/jolicar/GSoC2020/wiki/GSoC2020-Student)

**Mentors:** Oscar Martinez, Mario Carrera and jjdelcerror

**Company 1:** [OSGeo Web](https://www.osgeo.org/) / [OSGeo repository](https://github.com/OSGeo)

**Company 2:** [gvSIG Web](http://www.gvsig.com/en/home) / [gvSIG Association repository](https://github.com/gvSIGAssociation)  / [gvSIG blog](https://blog.gvsig.org/) 

## Brief description 
My project seeks to improve the topology motor of gvSIG Desktop. Also I would like to correct some topology rules and implant three new rules.

The topology rules that I want modify are TopologyRuleMustBeProperlyInsidePolygonsPoint and TopologyRuleContainsPointPolygon. The new rules to create are TopologyRuleContainsOnePointPolygon, TopologyRuleMustCoverEachOtherPolygon and UDR (TopologyRuleUserDefinedRule).

I have to do code implementation, create or update the documentation and create a test plan too.

## State of software BEFORE GSoC
gvSIG desktop software has some topology rules but after studying these in my internship at gvSIG Association that I have already completed I detected some errors and important absence of useful topology rules for the users.

## The addition that your project will bring to the software
My project debug errors and create new functions on the topology tool of gvSIG Desktop. This work will make the software more strong and competitive.

## gvSIG Topology Framework
* This [link](https://blog.gvsig.org/2019/02/12/towards-gvsig-2-5-topology/) of gvSIG blog shows information about the topology framework and how it works.
* The following [link](https://github.com/gvsig-sandbox) shows the last works on topology framework developed at GSoC 2019. 
* The next [link](https://wiki.osgeo.org/wiki/New_rules_for_the_Topology_Framework_in_gvSIG_Desktop_(_GSoC_2020_)) directs you to other topology project of GSoC 2020.

### *Topology Rules to develop*
- [x] [TopologyRuleMustBeProperlyInsidePolygonsPoint](https://github.com/jolicar/TopologyRuleMustBeProperlyInsidePolygonsPoint)
- [x] [TopologyRuleContainsPointPolygon](https://github.com/jolicar/TopologyRuleContainsPointPolygon)
- [x] [TopologyRuleContainsOnePointPolygon](https://github.com/jolicar/TopologyRuleContainsOnePointPolygon)
- [x] [TopologyRuleMustCoverEachOtherPolygon](https://github.com/jolicar/TopologyRuleMustCoverEachOtherPolygon)
- [x] [UDR (TopologyRuleUserDefinedRule)](https://github.com/jolicar/TopologyRuleUserDefinedRule)

## Final work
As result of project I implemented five topology rules, three new rules and two existing rules with problems. The next links load each rule's repository.
- [TopologyRuleMustBeProperlyInsidePolygonsPoint](https://github.com/jolicar/TopologyRuleMustBeProperlyInsidePolygonsPoint)
- [TopologyRuleContainsPointPolygon](https://github.com/jolicar/TopologyRuleContainsPointPolygon)
- [TopologyRuleContainsOnePointPolygon](https://github.com/jolicar/TopologyRuleContainsOnePointPolygon)
- [TopologyRuleMustCoverEachOtherPolygon](https://github.com/jolicar/TopologyRuleMustCoverEachOtherPolygon)
- [UDR (TopologyRuleUserDefinedRule)](https://github.com/jolicar/TopologyRuleUserDefinedRule)

Each repository has the rule's documentation, fixed action's documentation, rule's code, rule's image and rule's test plan.

Also the following links show the changes on topology core of gvSIG Desktop. This changes were made to allow additional parameter in some topology rules like UDR (TopologyRuleUserDefinedRule).
- [Topology core change "Revisión 2067"](http://devel.gvsig.net/redmine/projects/gvsig-projects-pool/repository/revisions/2067)
- [Topology core change "Revisión 2174"](http://devel.gvsig.net/redmine/projects/gvsig-projects-pool/repository/revisions/2174)

You can see in next link the Final report of the project.
- [Final report](https://github.com/jolicar/GSoC2020/wiki/Final-report)

# Timeline

## Community Bonding,  *May 04, 2020 - May 31, 2020*
- [x] Familiarize with the mentors.
- [x] Familiarize with the gvSIG community.
- [x] [Help to fixed coding bugs.](https://redmine.gvsig.net/redmine/projects/gvsig-desktop/activity)
- [x] Create a wiki page for the project.
- [x] Introduce yourself and your project in SOC mailing list.
- [x] gvSIG topology desktop core initial research.
- [x] Create and set up repository.
- [x] Create a strategy to implement the rules.

## Coding time,  *June 01, 2020 – August 24, 2020*

### *Week 1, June 01, 2020 – June 07, 2020*
#### TopologyRuleMustBeProperlyInsidePolygonsPoint (1/2) 
- [x] [Rule and actions documentation.](https://github.com/jolicar/TopologyRuleMustBeProperlyInsidePolygonsPoint/blob/master/readme.md)
- [x] [Create test plan.](https://github.com/jolicar/TopologyRuleMustBeProperlyInsidePolygonsPoint/tree/master/testing/cases/TP00_TopologyRules/RU01_MustBeProperlyInsidePolygon)
- [x] [Weekly report.](https://github.com/jolicar/GSoC2020/wiki/Weekly-report-1,-June-01,-2020-%E2%80%93-June-07,-2020)

### *Week 2, June 08, 2020 – June 14, 2020*
#### TopologyRuleMustBeProperlyInsidePolygonsPoint (2/2)
- [x] [Code implementation.](https://github.com/jolicar/TopologyRuleMustBeProperlyInsidePolygonsPoint/tree/master/code)
- [x] Test and debug the code.
- [x] [Weekly report.](https://github.com/jolicar/GSoC2020/wiki/Weekly-report-2,-June-08,-2020-%E2%80%93-June-14,-2020)

### *Week 3, June 15, 2020 – June 21, 2020*
#### TopologyRuleContainsPointPolygon (1/2)
- [x] [Rule and actions documentation.](https://github.com/jolicar/TopologyRuleContainsPointPolygon/blob/master/readme.md)
- [x] [Create test plan.](https://github.com/jolicar/TopologyRuleContainsPointPolygon/tree/master/testing/cases/TP00_TopologyRules/RU00_ContainsPoint)
- [x] [Weekly report.](https://github.com/jolicar/GSoC2020/wiki/Weekly-report-3,-June-15,-2020-%E2%80%93-June-21,-2020)

### *Week 4, June 22, 2020 – June 28, 2020*
#### TopologyRuleContainsPointPolygon (2/2)
- [x] [Code implementation.](https://github.com/jolicar/TopologyRuleContainsPointPolygon/tree/master/code)
- [x] [Create createPoint action.](https://github.com/jolicar/TopologyRuleContainsPointPolygon/blob/master/code/createPointAction.py)
- [x] Test and debug the code.
- [x] [Weekly report.](https://github.com/jolicar/GSoC2020/wiki/Weekly-report-4,-June-22,-2020-%E2%80%93-June-28,-2020)

### *Week 5, June 29, 2020 – July 05, 2020*
#### TopologyRuleContainsOnePointPolygon (1/2)
- [x] [Rule and actions documentation.](https://github.com/jolicar/TopologyRuleContainsOnePointPolygon/blob/master/readme.md)
- [x] [Create test plan.](https://github.com/jolicar/TopologyRuleContainsOnePointPolygon/tree/master/testing/cases/TP00_TopologyRules/RU02_ContainsOnePoint)
- [x] [Weekly report.](https://github.com/jolicar/GSoC2020/wiki/Weekly-report-5,-June-29,-2020-%E2%80%93-July-05,-2020)

### *Week 6, July 06, 2020 – July 12, 2020*
#### TopologyRuleContainsOnePointPolygon (2/2)
- [x] [Code implementation.](https://github.com/jolicar/TopologyRuleContainsOnePointPolygon/tree/master/code)
- [x] Create [CreateFeature](https://github.com/jolicar/TopologyRuleContainsOnePointPolygon/blob/master/code/createPointAction.py) and [DeleteFeature](https://github.com/jolicar/TopologyRuleContainsOnePointPolygon/blob/master/code/deletePolygonAction.py) actions.
- [x] Test and debug the code.
- [x] [Weekly report.](https://github.com/jolicar/GSoC2020/wiki/Weekly-report-6,-July-06,-2020-%E2%80%93-July-12,-2020)

### *Week 7, July 13, 2020 – July 19, 2020*
#### UDR (TopologyRuleUserDefinedRule) (1/4)
- [x] [Rule documentation.](https://github.com/jolicar/TopologyRuleUserDefinedRule/blob/master/readme.md)
- [x] [Create test plan.](https://github.com/jolicar/TopologyRuleUserDefinedRule/tree/master/testing/cases/TP00_TopologyRules/RU03_UserDefinedRule)
- [x] [Weekly report.](https://github.com/jolicar/GSoC2020/wiki/Weekly-report-7,-July-13,-2020-%E2%80%93-July-19,-2020)

### *Week 8, July 20, 2020 – July 26, 2020*
#### UDR (TopologyRuleUserDefinedRule) (2/4)
- [x] [Changes in topology core of gvSIG Desktop. Add new methods; CreateRuleParameters, SetParameters and GetParameters and modify class; TopologyRuleFactory, TopologyRule and CreateRuleDialog.](http://devel.gvsig.net/redmine/projects/gvsig-projects-pool/repository/revisions/2067)
- [x] [Weekly report.](https://github.com/jolicar/GSoC2020/wiki/Weekly-report-8,-July-20,-2020-%E2%80%93-July-26,-2020)

### *Week 9, July 27, 2020 – August 02, 2020*
#### UDR (TopologyRuleUserDefinedRule) (3/4)
- [x] [Code implementation.](https://github.com/jolicar/TopologyRuleUserDefinedRule/tree/master/code)
- [x] [Weekly report.](https://github.com/jolicar/GSoC2020/wiki/Weekly-report-9,-July-27,-2020-%E2%80%93-August-02,-2020)

### *Week 10, August 03, 2020 – August 09, 2020*
#### UDR (TopologyRuleUserDefinedRule) (4/4)
- [x] [Create DeleteFeature action.](https://github.com/jolicar/TopologyRuleUserDefinedRule/blob/master/code/deleteFeatureAction.py)
- [x] Test and debug the code.
- [x] [Weekly report.](https://github.com/jolicar/GSoC2020/wiki/Weekly-report-10,-August-03,-2020-%E2%80%93-August-09,-2020)

### *Week 11, August 10, 2020 – August 16, 2020*
#### TopologyRuleMustCoverEachOtherPolygon (1/2)
- [x] [Rule and actions documentation.](https://github.com/jolicar/TopologyRuleMustCoverEachOtherPolygon/blob/master/readme.md)
- [x] [Create test plan.](https://github.com/jolicar/TopologyRuleMustCoverEachOtherPolygon/tree/master/testing/cases/TP00_TopologyRules/RU04_MustCoverEachOther)
- [x] [Weekly report.](https://github.com/jolicar/GSoC2020/wiki/Weekly-report-11,-August-10,-2020-%E2%80%93-August-16,-2020)

### *Week 12, August 17, 2020 – August 23, 2020*
#### TopologyRuleMustCoverEachOtherPolygon (2/2)
- [x] [Code implementation.](https://github.com/jolicar/TopologyRuleMustCoverEachOtherPolygon/tree/master/code)
- [x] Create [CreateFeature](https://github.com/jolicar/TopologyRuleMustCoverEachOtherPolygon/blob/master/code/createPolygonAction.py) and [DeleteFeature](https://github.com/jolicar/TopologyRuleMustCoverEachOtherPolygon/blob/master/code/deletePolygonAction.py) actions.
- [x] Test and debug the code.
- [x] [Weekly report.](https://github.com/jolicar/GSoC2020/wiki/Weekly-report-12,-August-17,-2020-%E2%80%93-August-23,-2020)

## Submit time, *August 24, 2020 - August 31, 2020*
- [x] [Final report.](https://github.com/jolicar/GSoC2020/wiki/Final-report)