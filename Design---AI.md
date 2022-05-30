![under-construction](http://www.wonder-tonic.com/geocitiesizer/images/underconstruction.gif)![under-construction](http://www.wonder-tonic.com/geocitiesizer/images/underconstruction.gif) This area under construction! ![under-construction](http://www.wonder-tonic.com/geocitiesizer/images/underconstruction.gif)![under-construction](http://www.wonder-tonic.com/geocitiesizer/images/underconstruction.gif)

This page will be updated after #266 and #137 to discuss more about how the AI works.

tl;dr: The AI is going to have several different layers (components) that interact with each other.  How many is TBD, and it will likely change as more components are added.

Where feasible, these components will be pluggable.  Interfaces will have to be defined, since one component of the AI may refer to another component of the AI to help make a decision.

An example of this is that the CityProductionAI, which decides what cities will build, will reference the StrategicPriorityAI, which contains information about (and decides upon) strategic priorities for the AI.  If the strategic priority is expansion, building settlers is more likely; if it's the space race, building libraries is more likely; if it's securing a source of horses, military units are more likely.

It's important to remember that this is all still very early in its lifecycle, and the 1995-style intro to this page is intentionally pointing that out.