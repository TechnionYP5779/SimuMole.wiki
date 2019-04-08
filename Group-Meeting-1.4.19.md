# Subject:
## Shifting the direction of our project.

* In this meeting we talked about the known implementation to solve our client's molecular dynamic interaction request (After researching the subject thoroughly the week before).
We came to a conclusion that there are some known, proven application to those problems (for example, OpenMM), with their only drawbacks being that they are not too friendly to the inexperienced user (such as our client, who was completely shocked when we showed her an implementation of her request using those tools).

* After we talked with Boaz about it, it was agreed that "reinventing the wheel" in this case is not a great idea, since those products are highly professional and our implementation will be no match. Instead, we decided to shift the original idea of our project:

  * Instead of creating the molecular dynamic simulation ourselves, we will focus on making the existing process of creating them using several tools - easier.

  * For that, we will be using OpenMM to create the MD simulation, PyMol to visualize the simulation created by OpenMM, and work to create a web-application where the users entire "work" will be to upload the requested molecule's PDB files, and he will receive the simulation. As easy as that.

We divided the work and created issues.