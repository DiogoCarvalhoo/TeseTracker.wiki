## Description

This page contains a record of each meeting where it summarizes the main topics addressed.
<br>

## Record Template

**Meeting ID:** _\[meeting_number\];_

**Participants:** _\[list_of_participants\];_

**Date:** _\[when_it_took_place (day-month-year)\];_

**Duration:** _\[meeting_duration\];_

**Local:** _\[where_it_took_place\];_

**Summary:**

* _\[first_main_aspect_addressed\];_
* _...._
* _\[last_main_aspect_addressed\];_

## Meeting 28/09

**Meeting ID:** 1;

**Participants:** Diogo Carvalho, Nuno Sá Couto, João Leal;

**Date:** 28-09-2022;

**Duration:** 25 minutes;

**Local:** Microsoft Teams Platform;

**Summary:**

* Initial presentations;
* Description of tesis proposal, its importance and integration in the current company business environment;
* Initial goals definition:
  * State-of-art review;
  * Creation of code repository and product backlog definition;
  * Revision of Cloud and Kubernetes Concepts;
* Definition of the adoption of an agile development methodology with 2-weeks sprints.

## Meeting 14/10

**Meeting ID:** 2;

**Participants:** Diogo Carvalho, Nuno Sá Couto, João Leal;

**Date:** 14-10-2022;

**Duration:** 40 minutes;

**Local:** Microsoft Teams Platform;

**Summary:**

* Review of the last two weeks;
* Decision regarding which tool will be used to keep track of agile development (Gitlab Issues/Board).
* Defined what will be executed on the following two weeks:
  * Initiate the analysis of the literature;
* Discussion towards which services/technologies might be used such as:
  * Docker
  * Kubernetes
  * Managed Services vs Non-Managed Services
  * Terraform
  * Ansible
  * Other technologies

## Meeting 26/10

**Meeting ID:** 3;

**Participants:** Diogo Carvalho, João Leal;

**Date:** 26-10-2022;

**Duration:** 20 minutes;

**Local:** Microsoft Teams Platform;

**Summary:**

* Review of the last two weeks;
* Clarification of doubts regarding how the application must operate, meaning, how the portability between cloud providers will be handled.
* Superficial guidance on how permissions will be granted for the application to create/manage resources in client's cloud account.
* Definition of the work to be executed in the following weeks:
  * Continue state-of-art review
  * Continue with Kubernetes learning

## Meeting 09/11

**Meeting ID:** 4;

**Participants:** Diogo Carvalho, Nuno Sá Couto, João Leal;

**Date:** 09-11-2022;

**Duration:** 35 minutes;

**Local:** Microsoft Teams Platform;

**Summary:**

* Review of the last two weeks;
* Clarification of doubts regarding to the agile development and managament process in Gitlab (Use of Milestones and Boards).
* Discussion regarding Terraform technology, its capabilities and explanation of both developed modules.
* Point of situation regarding state-of-art review. Dicussing about OASIS TOSCA standard (What it is and possible adoption in our project).
* Definition of the work to do in next 2 weeks: Continue with literature review more focused on OASIS TOSCA standard in order to understand if it can be integrated in our thesis. System architecture adaptation if necessary, according to the decision taken regarding the standard.


## Meeting 23/11

**Meeting ID:** 5;

**Participants:** Diogo Carvalho, Nuno Sá Couto, João Leal;

**Date:** 23-11-2022;

**Duration:** 30 minutes;

**Local:** Microsoft Teams Platform;

**Summary:**

* Review of the last two weeks;
* Discussion related to how our application will be used by clients in a minimalist use case scenario to better understand what we are building.
* Identification of where would OASIS TOSCA be integrated in our system and what benefits could be get with its integration.
* Definition of the work to do in next 2 weeks: Focus on creating a proof-of-concept to port a simple webserver-only application deployed on Kubernetes cluster to a different cloud provider. Continue with literature review focused on OASIS TOSCA and other standards such as OASIS CAMP and OCCI.

## Meeting 14/12

**Meeting ID:** 6;

**Participants:** Diogo Carvalho, João Leal, José Luis Oliveira.

**Date:** 14-12-2022;

**Duration:** 45 minutes;

**Local:** Microsoft Teams Platform;

**Summary:**

* Review of the work performed on the last 3 weeks;
* Discussion about the best approach to follow to read input data files from the client: Solution found was to replicate each input file in a unique directory inside server and run terraform init and plan to generate a JSON file with the information.
* Discussion about the best approach to follow to interpret the resources from the original terraform: Solution found was to use an object oriented approach and create classes to represent each type of resources in each provider.
* Definition of the work to be done in the following week: Keep working on proof-of-concept to understand what can and cannot be done regarding resources conversion.

## Meeting 21/12

**Meeting ID:** 7;

**Participants:** Diogo Carvalho, Nuno Sá Couto.

**Date:** 21-12-2022;

**Duration:** 35 minutes;

**Local:** Microsoft Teams Platform;

**Summary:**

* Review of the work performed on the last week;
* Notify my advisors that it was necessary to change the way the initial client's data was being read: The previous solution (terraform init + terraform plan -> read json plan) had lack of information regarding resources relations. New approach is to ask client only for terraform state file and convert this file to JSON format. This way I obtained gains in terms of performance as well.
* Identification of main topics to be addressed in pré-dissertation.
* Definition of the work to be performed on the following 2 weeks: Moving forward with pré-dissertation and plan the work to be done in the following semester