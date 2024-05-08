# Background
Creating a server that supports the SmartDots API allows  users to manage the storage of the necessary information about samples and associated images to be able to annotate them.

Doing so enables independent use of the SmartDots client application without a dependence on the ICES server as well as promoting compatibilities between other groups that support the API.

Motivation to create such a server includes desire to have autonomy over server performance, account management, etc.

# ICES events
Many otolith exchanges that use SmartDots are done under the auspice of ICES. In these cases, SmartDots uses the ICES system where events are created and managed by otolith coordinators from member countries. Access to these systems require login privileges to the ICES system.


# Requirements to support the SmartDots API

For other usage of SmartDots, an underlying system can be made usable by the application by providing the appropriate Application Programming Interface.

The SmartDots application expects that the information about specimens and their associated otoliths be defined and provided following a given data dictionary. It also expects that users who are doing annotations be defined, and can be authenticated through the API,  and that images of otoliths be available in bitmap format.

The basic system that could support the SmartDots API can be summarised in the following diagram.

![api_drawing](https://github.com/ices-eg/SmartDots/assets/1110182/118c7ff1-b4ad-40f3-98e5-3975a4c9bc52)

Examples of systems that support the SamrtDots API include DFO Dots, DTU Dots, ...

# API technical documentation
The technical details of the SmartDots Application Programming Interface can be found in the ICES library.

[Link to SmartDots Web API – Technical documentation](https://ices-library.figshare.com/articles/report/SmartDots_Web_API_-_Technical_documentation/18624023)
