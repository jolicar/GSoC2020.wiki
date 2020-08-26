Hello everyone;

The GSoC2020 period code is finished. Now is time to present the final report of my project. The work during this three months was a great experience and a huge challenge to develop mys skills. I want to say thank you to Google, OSGeo an gvSIG for this opportunity.

This report is done according to Google's Guidelines and OSGeo GSoC Admins recomendations.

1. Title: New rules for the Topology Framework in gvSIG Desktop  
   Orcanization: gvSIG under OSGeo

2. Abstract: The project improves the topology motor of gvSIG Desktop. In these three months I have implemented five topology rules, three new rules and two existing rules with problems.

The topology rules that I want modify are TopologyRuleMustBeProperlyInsidePolygonsPoint and TopologyRuleContainsPointPolygon. 

* TopologyRuleMustBeProperlyInsidePolygonsPoint; The rule evaluates the point situation in or out polygons. This point's rule return True when the points falls within the polygon's area, not on the boundary or out of it.
* TopologyRuleContainsPointPolygon: If each polygon have at least one point inside, the rule returns True. The points has to fall within the polygon's area, not on the boundary or out of it.

The new rules to create are TopologyRuleContainsOnePointPolygon, TopologyRuleMustCoverEachOtherPolygon and UDR (TopologyRuleUserDefinedRule).

* TopologyRuleContainsOnePointPolygo;  If each polygon has only one point inside, the rule returns True. The point has to fall within the polygon's area, not on the boundary or out of it. 
* TopologyRuleMustCoverEachOtherPolygon; All dataset 2 polygon areas must cover the dataset 1 polygon area and all dataset 1 polygon areas must cover the dataset 2 polygon area too. The rule returns False when a part of the dataset 1 polygon area or dataset 2 polygon area is not covered or not completely covered.
* UDR (TopologyRuleUserDefinedRule); This rule allows the user to define a data check expression and another expression to correct it. The dataset features are evaluated for the check expression and it gives a boolean. If the result is False,the feature dont fulfill the rule and it creates a entry in the error report. If the result is True, the feature fulfills the expression. On Inspector de errores del Plan de topologia window we can remove the feature or apply the corrective expression.

I had to create or update the documentation and create a test plan too.

3. The state of software BEFORE your GSoC: GvSIG desktop software has some topology rules but after studying these in my internship at gvSIG Association that I have already completed I detected some errors and important absence of useful topology rules for the users.

On development gvSIG Desktop had all GUI on his topology project. I just need to modify the create rule GUI to allow additional parameters

4. The addition (added value). The project is complete and the two new main additions are:

* Five completly functional topology rules with new documentation and operative fixes actions.
* A new changes on topology core of gvSIG Desktop. This allows additional parameters in some topology rules. This changes can be useful in new rules implementation.

5. Future work to this project. The project is complete but it always can be improved. A possible improvement are the creation of new fixed action for these five topology rules. For example, the Subtract fixed action to MustCoverEachOtherPolygon topology rule. This fix action deletes the no overlapping part to wrong features. 

6. Links

7. Images

8. 