## Forward
Desmond is a software made for Linux, a Windows version does not exist, and since I don't have a Linux computer I can't operate the software. Thus my analysis of the software comes only from online tutorials and the user guide.

## What Desmond Can Do
From online guides it looks like you can use Desmond to run simulations on proteins using PDB files, though I'm not sure if it can be used for interactions between 2 proteins like we need. The simulation also doesn't take place in a vacuum, but rather in water. Both the water molecules and salt ions in the water (depending on salt concentration) are taken into account during the simulation.  
The simulation itself is configured through another program called Maestro. Depending on the simulation and processing power, the amount of time needed to finish the simulation and get its output can take hours to even days. Once the simulation is complete Maestro can take the simulation output file and display the simulation itself.  
Maestro has a rich UI for displaying the simulation, allowing the user to change view perspective, hide molecules (such as the water molecules), display the protein in primary or secondary structure, and more. The simulation can also be exported as an MPEG file which can be viewed outside of Maestro.

## Why I Think We Shouldn't Use Desmond
Even if the Linux environment wasn't an issue, I don't believe Desmond will fit our needs. First of all it basically does the job for us as it calculates the entire simulation, we can't even design a UI around the output of the simulation because such a program already exists (Maestro). Second, according to the license we are not allowed to change the program or copy parts of the code, thus we can't use the code responsible for calculating potential energy for example.  
Due to these reasons I believe Desmond can't be used in our project.