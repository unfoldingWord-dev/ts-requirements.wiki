##Project
Some creative work available for translation that has at least one `Source Translation`.

A project id must not contain any hyphens.

##Category
A single term of categorization for the purpose of organizing related `Project`s into navigable groups. For example `New Testament` and `Old Testament`. A project may have none or multiple `Category`s.

##Project Category
A representation of both `Project`s `and Category`s. A single `Project Category` may either represent a single `Project` or a single `Category`. In this manner whenever the user sees a list of `Project`s and/or `Category`s in the application they are actually seeing a list of `Project Category`s that are rendered appropriately depending on what they are representing.

This can be thought of as a light wrapper around `Project`s and `Category`s purely for the purpose of better programming abstraction.

##Target Language
A language into which any project may be translated.

A target language id may contain hyphens.

##Target Translation
The creative work of translating a single `Project` into a single `Target Language`.

A `Target Translation` is the result of a translator actually performing the work of translating a `Project` into a `Target Language`. This creative work is what gets uploaded to Door43 and progresses from checking level 1 on up.

Information regarding `Source Language`s used in the translation in addition to other information will be included as meta data, however these are not considered structural to the definition of `Target Translation`. That is to say, a `Target Translation` can be effectively represented as just a `Project` and `Target Language` without any other information.

This is composed of one each of
* `Project`
* `Target Language`

> IMPORTANT! we are changing the definition of a target translation to include a resource. This can be any resource available in the source project.

##Source Language
A language in which a translation of a single `Project` exists and has met or exceeded checking level 3.

>Note: In order to be considered a `Source Language` only one of it's `Resource`s need meet or exceed checking level 3.

A source language id may contains hyphens.

##Resource
A set of translated materials under a single `Source Language`. A `Source Language` may have one or more `Resource`s which represent different translation versions within that `Source Language`.

A resource id must not contain any hyphens.

##Source Translation
A translation of a single `Project` which has met or exceeded checking level 3.

More specifically this represents a single `Resource` within a single `Source Language` within a single `Project`. The difference between this construct and a normal `Resource` is it directly contains information about the `Source Language` and the `Project`. This encapsulation allows for better abstraction without misrepresenting the programmers intent.

This is composed of one each of
* `Project`
* `Source Language`
* `Resource`