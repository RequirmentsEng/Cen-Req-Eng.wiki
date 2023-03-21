# System Definition Document /Business Requirements Specification (BRS)


## Description
This is a user document, the SRS is for developers. This should not be a very technical or formal document. This may be written by the user, business analysts, the developer, or a combination.

The motivation for Metron Surveying and Mapping to create this software and why this is being developed and or changed is for many reasons. The old software is much outdated and doesn't work with new systems like windows ten so computers are using things like windows 7 or XP. Which all of these systems could be easily backdoored and or brute forced as they are no longer getting updates from windows. These systems are no longer supported by windows themselves. The old system also doesn't work seamless with the new logging technologies, we must update the system so that we can take accurate surveys. If these surveys are proven to be inaccurate by the customer our company Metron Surveying and Mapping will be held liable and will most likely be sued. In order to pursue new larger clients we must be able to ensure that we will be taking accurate measurements and prove this is reliable. The business has been established for a long time so the name is already well know. The business model has been to always provide accurate measurements, and to do so in a reasonable time. The company never takes on clients when they know they will not be able to get to them without great delays. This has kept the customers very satisfied for a long time as they are never waiting months on end for surveys.

The information elements of the BRS should be specified by the business. Business management should be
responsible for the content of the specification. The BRS serves as the basis of the stakeholders' active participation in the requirement processes. For example, a business analyst or representative user from the business can review the BRS and discuss the business model or operation, business management can revise the BRS, or a system analyst can review the BRS and discuss potential technical solutions. Typical types of requirements included in the BRS are organizational requirements and business requirements. (Was not provided by business in time)

# FROM EXAMPLE(wasnt sure if this was needed but added it incase)
As it relates to Standard 29148-2018, this should follow 9.3 Business requirement specification (BRS). This document is sometime created instead of, and sometimes created in addition to, the 9.4 Stakeholder requirements specification (StRS), 9.5 System requirements specification (SyRS), and Annex B Concept of operations (ConOps). 29148 notes that the StRS is often identified with the business requirement specification (BRS) in many industries. Users of this document can combine the StRS with the BRS according to the users’ environment


## 9.2.1     Identification
a) Metron Surveying & Mapping
b) revision notice.
9.2.2 Front matter
a) a table of contents;
b) a list of figures; and
c) a list of tables.
9.2.3     Definitions

## 9.2.4 References
a) provide a complete list of all documents referenced elsewhere;
b) identify each document by title, report number (if applicable), date and publishing organization; and
c) specify the sources from which the references can be obtained.
9.2.5     Acronyms and abbreviations
Spell out or define all acronyms and abbreviations used in the documents.
ABC – Airborne Control. See AIRBORNE CONTROL SURVEY.
ACQ (Land Status Records) – Acquired.
ACSM – American Congress on Surveying and Mapping. 
CANC (Land Status Records) – Cancellation, Cancelled.


## 9.3.1 BRS overview
This subclause defines the normative content of the business requirements specification (BRS). The
project shall produce the following information item content in accordance with the project’s policies
with respect to the business requirements specification. Organization of the content such as the order
and section structure may be selected in accordance with the project’s information management
policies.
## 9.3.2 Business purpose
Describe at the organization level the reason and background for which the organization is pursuing
new business or changing the current business in order to fit a new management environment. In this
context it should describe how the proposed system will contribute to meeting business objectives.
## 9.3.3 Business scope
Define the business domain under consideration by:
a) identifying the business domain by name;
b) defining the range of business activities included in the business domain concerned. The scope can
be defined in terms of divisions in the organization and external entities that relate directly to the
business activities, or functions to be performed by the business activities. It is helpful to show
environmental entities that are outside of the scope;
c) describing the scope of the system being developed or changed. The description includes
assumptions on which business activities are supported by the system.
© ISO/IEC 2018 – All rights reserved
58 © IEEE 2018 – All rights reserved
Authorized licensed use limited to: Florida Gulf Coast University. Downloaded on March 04,2023 at 23:15:30 UTC from IEEE Xplore. Restrictions apply.
ISO/IEC/IEEE 29148:2018(E)
9.3.4 Business overview
Describe major internal divisions and external entities of the business domain concerned and how they
are interrelated. A diagrammatic description is recommended.
9.3.5	 Major Stakeholders
List the major stakeholders or the classes of stakeholders and describe how they will influence the
organization and business, or can be related to the development and operation of the system.
9.3.6 Business environment
Define external and internal environmental factors that should be taken into consideration in
understanding the new or existing business and eliciting the stakeholder requirements for the system to
be developed or changed. The environmental factors should include possible influences to the business
and consequently the system from external conditions like market trends, laws and regulations, social
responsibilities and technology base.
9.3.7	 Mission, goals and objectives
Describe the business results to be obtained through or by the proposed system.
9.3.8 Business model
Describe methods by which the business mission is expected to be achieved. The description should
be concentrated on the methods supported by the system to be developed or changed with the items
such as product and services, geographies and locales, distribution channels, business alliance and
partnership, and finance and revenue model.
NOTE Detailed discussions and definitions of the business model elements can be found in Business
Motivation Model (BMM) Specification by OMG.
9.3.9 Information environment
Describe the overall strategy for the organization level decisions on common bases for multiple
information systems. It should include the following items.
a) project portfolio – when multiple system projects are running or planned to pursue the same
business goal, the priority, relative positioning and possible constraints come from the portfolio
management strategy.
b) long term system plan – when common system infrastructure or architecture has been decided
or planned, it should be described as constraints on possible design decisions.
c) database configuration – an organization level database configuration plan and possible
constraints on availability and accessibility of organization global data should be specified.
9.3.10 Business processes
Provide description of the procedures of business activities and possible system interfaces within the
processes. The purpose of this information item is to represent how and in which context the system
supports the business activities. In general, business processes make an ordered structure with
decomposition and classification. Each business process should be uniquely named and numbered in
the structure. The description of the individual business process should be represented as a diagram
representing a sequence of activities.
© ISO/IEC 2018 – All rights reserved
© IEEE 2018 – All rights reserved 59
Authorized licensed use limited to: Florida Gulf Coast University. Downloaded on March 04,2023 at 23:15:30 UTC from IEEE Xplore. Restrictions apply.
ISO/IEC/IEEE 29148:2018(E)
9.3.11 Business operational policies and rules
Describe logical propositions applied in conducting the business processes. The propositions may
be conditions to start, branch and terminate the sequence of the business activities in the business
processes; criteria for judgment in the business processes; or formula to evaluate a quantity, which
will likely be addressed in functional requirements in the SyRS and SRS. The policies and rules shall be
uniquely named and numbered, and shall be referenced in the description of the business processes.
9.3.12 Business operational constraints
Describe conditions to be imposed in conducting the business process. The conditions may be on a
performance constraint (e.g., the process shall be finished within a day after the triggering event
occurs), or may be from a management requisite such as 'every occurrence of the process shall be
monitored and recorded'.
9.3.13 Business operational modes
Describe methods to conduct the business operation in an unsteady state, for example, a state when
business operations might be extremely busy due to some intensive occurrence of events. An unsteady
state of business operation includes a manual operation mode when the proposed system is not
available due to some unexpected situation like an accident or natural disaster.
9.3.14 Business operational quality
Define the level of quality required for the business operation. For example, a business process may
address required urgency with higher priority than the reliability of the business process.
NOTE This can include high-level objectives for usability and quality in use (effectiveness, efficiency,
satisfaction and freedom from risk from use, see ISO 9241-220:—, 9.3.1.1).
9.3.15 Business structure
Identify and describe the structures in the business relevant to the system, such as organizational
structure (divisions and departments), role and responsibility structures, geographic structures and
resource sharing structures. There may be a need to align the system functions to these structures and
to support future structural changes.
9.3.16	 High-level operational concept
Describe the proposed system in a high-level manner, indicating the operational features that are to be
provided without specifying design details. The following information should be included:
a) operational policies and constraints;
b) description of the proposed system;
c) modes of system operation;
d) user classes and other involved personnel; and
e) support environment.
NOTE Detailed discussion of the information item content for the System Operational Concept Document is
in Annex A, particularly A.2.5.
9.3.17	 High-level operational scenarios
Describe examples of how users/operators/maintainers will interact with the system in important
contexts of use. The high-level scenarios are described for an activity or a series of activities of business
© ISO/IEC 2018 – All rights reserved
60 © IEEE 2018 – All rights reserved
Authorized licensed use limited to: Florida Gulf Coast University. Downloaded on March 04,2023 at 23:15:30 UTC from IEEE Xplore. Restrictions apply.
ISO/IEC/IEEE 29148:2018(E)
processes supported by the system. The scenarios should be uniquely named and numbered and should
be referenced in the description of the business processes in 9.3.9.
NOTE More information for the context of use and the usability requirements can be found in ISO/IEC 25030,
ISO/IEC TR 25060, ISO 9241-220 and ISO 9241-210.
9.3.18	 Other high-level life-cycle concepts
Describe how the system of interest is to be acquired, deployed, supported and retired.
9.3.19 Project constraints
Describe constraints to performing the project within cost and schedule.
CBWR (Land Status Records) – Coos Bay Wagon Road.
CC (Land Status Records) – Cash certificate.
CC – Closing Corner.
CDI (Land Status Records) – Control Document Index.

Description
This is a document for users, while the SRS is for developers. It should not be overly technical or formal. It may be 
written by a business analyst, the user (a domain expert), the developer, or a combination (maybe with help of RE 
consultants). 
The Business Requirements Specification (BRS) describes the organization’s motivation for why the system is being 
developed or changed, defines processes and policies/rules under which the system is used and documents the top-
level requirements from the stakeholder perspective including expressing needs of users/operators/maintainers as 
derived from the context of use in a specific, precise and unambiguous manner. In a business environment, the BRS 
describes how the organization is pursuing new business or changing the current business in order to fit a new 
business environment, and how to utilize the system as a means to contribute to the business. The description 
includes, at the organization level, the organizational environment, goals and objectives, the business model, and the 
information environment, and, at the business operation level, the business operation model, business operation 
modes, business operational quality, organizational formation and concept of the proposed system. It is very 
important that the business management level should actively participate or lead the development of the business 
requirement specification. 
The information elements of the BRS should be specified by the business. Business management should be 
responsible for the content of the specification. The BRS serves as the basis of the stakeholders' active participation in 
the requirement processes. For example, a business analyst or representative user from the business can review the 
BRS and discuss the business model or operation, business management can revise the BRS, or a system analyst can 
review the BRS and discuss potential technical solutions. Typical types of requirements included in the BRS are 
organizational requirements and business requirements.
29148-2018 8.2.1
As it relates to Standard 29148-2018, this should follow 9.3 Business requirement specification (BRS). This document is 
sometime created instead of, and sometimes created in addition to, the 9.4 Stakeholder requirements specification (StRS), 
9.5 System requirements specification (SyRS), and Annex B Concept of operations (ConOps). 29148 notes that the StRS 
is often identified with the business requirement specification (BRS) in many industries. Users of this document can 
combine the StRS with the BRS according to the users’ environment.


