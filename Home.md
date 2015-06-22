##Terminology
Please understand the difference between features and modules.
* **Features** define the desired outcomes (requirements) to user interaction.
* **Modules** are logical building blocks that satisfy feature requirements.

Modules may have their own requirements that do not directly relate to any feature.

##Modules Specifications
translationStudio is broken up into a set of distinct and decoupled modules. This organization of logic allows developers to easily work on different components that connect seamlessly together and make test driven development must simpler to implement.

See [[Module Interfaces]] for detailed information about these modules.

##Module Priority
Developing modules in the correct order will allow the implementation of features to be to be accomplished more efficiently. You can view the current suggested order of module development at the [[Module Priority]]


##Feature Priority
Features often have requirements, or the system as a whole makes more sense if certain features are developed before others. You can view the current suggested order of feature development at the [[Feature Priority]].

##Feature Module Relationship
Features require certain modules in order to function properly. You can view which modules each feature requires at the [[Feature Module Relationship]].