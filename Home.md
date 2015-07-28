##Terminology
Please understand the difference between features and modules.
* **Features** define the desired outcomes (requirements) to user interaction.
* **Modules** are logical building blocks that satisfy feature requirements.

Modules may have their own requirements that do not directly relate to any feature.

##Standards
You can view a list of standard values in their raw form on the [[Technical Standards]] page. These are values such as ports, etc. that are used to communicate with the application.

##Modules Specifications
translationStudio is broken up into a set of distinct and decoupled modules. This organization of logic allows developers to easily work on different components that connect seamlessly together and make test driven development much simpler to implement.

See [[Module Interfaces]] for detailed information about these modules.

##Feature Priority
Features often have requirements, or the system as a whole makes more sense if certain features are developed before others. You can view the current suggested order of feature development at the [[Feature Priority]].