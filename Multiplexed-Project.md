Multiplexed projects require a few more steps to add compared to a label-free project.

This is an overview of how to add a multiplexed project.

## Add a New Project

![website_admin_multiplex1](https://user-images.githubusercontent.com/23535425/191860372-9201e90f-5086-4f37-b91f-4e76acd3e564.png)

Add a new project. In this case, it is called example2. Hit SAVE (bottom right) to save the project.

## Add Search Settings for the Project
![website_admin_multiplex2](https://user-images.githubusercontent.com/23535425/191860933-abc5ab66-afd2-4eb0-acdc-a109a7c66370.png)

In the search settings page, assign the project to the new project you added.

Configure the MS settings as desired.

![website_admin_multiplex3](https://user-images.githubusercontent.com/23535425/191860953-7c74543b-fc85-4e87-b7e5-af7ffaa924d0.png)

At the bottom of the search settings config, add the desired mods. In this case, we are adding a TMT 10-plex project so we add TMT 10-plex of K and TMT 10-plex of peptide N-term as fixed mods (along with any other desired mods, such as Oxidation of M as a variable mod). 

If the mod you desire is not added to the system, it will need to be added first.

![website_admin_multiplex4](https://user-images.githubusercontent.com/23535425/191861103-70b6d4bf-6eec-43ce-b5c5-330f795381ca.png)

The mod lists admin page lets one add mods, as desired. The default configuration (if ./loadconfig is used) will load TMT 6-plex, TMT 10-plex, and TMT 11-plex mods. iTRAQ is supported by the software and will be added to the default mods, in the future. The full list of supported mods is available at: https://omics.informatics.indiana.edu/MetaProD/software/default_modifications.tsv (use the Name field).

## Add the Reagent (if not yet added)

Reagents (TMT 10-plex, etc.) need to be added to the system. This lets the software know what the individual labels (e.g., TMT_126) so they can be assigned.

![website_admin_multiplex5](https://user-images.githubusercontent.com/23535425/191862532-b832c7c3-c776-4297-8b48-abc256877bc2.png)

TMT 6-plex, TMT 10-plex, and TMT 11-plex are added by default. More reagents will be added by default in the future.

## Configure Samples

It is important to assign the individual files to samples. The samples page lets one add samples to the system.

![website_admin_multiplex6](https://user-images.githubusercontent.com/23535425/191862829-254ce90f-19b6-444e-b39c-192a72f63fec.png)

Each fraction group or individual file (if no fractions) should be assigned a sample.

## Assign Samples

Assign each fraction group or individual file their sample in the queue page.

![website_admin_multiplex7](https://user-images.githubusercontent.com/23535425/191863034-fe42da96-5f95-4316-b518-106858a1de14.png)

In this case, all the CPTAC files in project example 2 are fractions from the same sample (17) so they all have been assigned to the sample called 17. For the full CPTAC project, there would be samples 1-22.

## Assign the Mulitplex labels

Once the reagents are added and the samples are assigned, one can configure what the individual labels represent in the sample.

![website_admin_multiplex8](https://user-images.githubusercontent.com/23535425/191863356-664e72ed-d460-4380-a8c6-4906eede9677.png)

First assign the project, then the sample, then the reagent. Once the reagent is assigned, the drop down boxes for Label should populate with the labels available for that reagent.

Assign each individual label for the reagent a phenotype. The phenotypes Control, Treatment, and Reference are currently supported (do not change these). Support for different phenotype assignments will happen in the future.

The identifier is generally related to the metadata for the study. In this case, 06CO002 (for example) represents a particular individual in the CPTAC study and Solid Tissue Normal represents the phenotype, but the exact format is not important, but they should be unique per project (i.e. do not reuse 06CO002 Solid Tissue Normal for another identifier in the same project.

## Run the project

The multiplexed project should now have everything configured and should be able to be run like any other project. See [Running Metaprod](https://github.com/mgtools/MetaProD/wiki/Running-MetaProD) for more information.


