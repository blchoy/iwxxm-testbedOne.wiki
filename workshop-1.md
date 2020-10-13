# Workshop 1

## I. Introduction

This is the first of a series of workshops to explore what and how meteorological (MET) information and services are being provided in the SWIM environment (MET on SWIM).  In this workshop, things (responsible entities, infrastructure, hardware and software, specifications, technologies, methodologies, procedures, etc.) which we believe are important for MET on SWIM are identified and discussed.

**CAVEAT:** Information provided on this wiki page is for the sake of debate and the reader shall not take this as the official understanding, opinion and/or decision of any person or organisation with regard to the actual implementation of MET on SWIM.

## II. The MET on SWIM setting

In this workshop we would like to explore what is the overall setting for an institution to set up and provide MET information and services over SWIM.

I would like to first look into some of the available documents.  The Manual on System Wide Information Management (SWIM) Concept (ICAO Doc.10039) defines SWIM Enterprise and SWIM Region as below:

* **SWIM Enterprise**.  A SWIM enterprise can be an ATM service provider (ASP), a group of ASPs, or an Airspace User, or an ATM support industry that has full control of the implementation planning and execution within the enterprise.

* **SWIM Region**.  A collection of SWIM enterprises that have agreed upon common regional governance and internal standards. A region will be delineated by the area of influence of a given governance structure that defines the standards, policies, etc. that are applicable to all the participants within the region.

Section 5.3 - Interconnecting SWIM Services Across ASP/Regional Boundaries further indicated that _"local SWIM enterprises are most likely to connect, by necessity, to similar enterprises through a series of bilateral agreements to achieve interoperability... there needs to be a means for the global provision and connection of services across SWIM enterprises."_

![image](https://user-images.githubusercontent.com/30064374/95828091-1892d280-0d67-11eb-85e6-28687398cadb.png)

To start the debate I would like to bring up the famous relationship diagram being promoted for SWIM (Diagram 1): 

![Block 3 Relationship](https://user-images.githubusercontent.com/30064374/95408993-5355ce80-0953-11eb-986d-bacaafba3367.png)

From a consumer's perspective, they may be seeing the following with instances of classes (or objects) from the above diagram (Diagram 2):

![Block 3 Interaction](https://user-images.githubusercontent.com/30064374/95408647-8c417380-0952-11eb-936a-289971d9b069.png)

The following diagram with existing/known entities in black borders/lines together with entities which I think is essential for a complete set up in pink borders/lines (Diagram 3):

![MET-SWIM Relationship](https://user-images.githubusercontent.com/30064374/95407611-16d4a380-0950-11eb-899c-2925235443af.png)

## III. The debate

### 1. The role of national centres and regional centres / brokers with B2C information exchange methods like MQ and Web Services

### 2. What is the need of our end-users?  Information or information service?