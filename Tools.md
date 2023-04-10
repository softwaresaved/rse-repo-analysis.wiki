# Tools

## Augur

Huge tool to build database of info from Git repositories. [Link to resulting schema](https://oss-augur.readthedocs.io/en/main/schema/toc.html).

It has Docker containers which run a database and API. Repositories can be added using their git ID ([docs](https://oss-augur.readthedocs.io/en/main/getting-started/command-line-interface/db.html#add-repos)).

Can it be used for repositories that I do not have e.g. push access to?

## GrimoireLab

[Link](https://chaoss.github.io/grimoirelab/)

Component [Perceval](https://github.com/chaoss/grimoirelab-perceval): Python API for retrieving data from repository. 

[Arthur](https://github.com/chaoss/grimoirelab-kingarthur): schedules and executes Perceval for larger amounts of software repositories. Uses Redis queue.