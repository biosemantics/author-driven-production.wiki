### Authors in the Driver's Seat: Fast, Consistent, Computable Phenotype Data and Ontology Production


**To sign up to help us evaluate the software prototypes or become a project advisor, please access**
**https://docs.google.com/spreadsheets/d/1dt7gwxlrJDNz83LEEwDvV-KfvAZg7l6wi6jeRH6AhVk/edit?usp=sharing**

## Introduction
Modern evolutionary research requires organism character data from multiple branches of the Tree of Life, but the majority of such data are in a “legacy” format that computers can not use. Highly trained postdoc scientists are employed to manually convert them. By one estimate one year’s worth of English biomedical journal publications alone would take a full-time postdoc over 30 years to convert. This manual process is fundamentally problematics for three reasons: First, it does not stop the continued publication of character descriptions in the legacy format. Second, it takes time away from highly trained scientists and preventing them from making new and more important discoveries. Third, it does not address the fundamental causes of large differences (~ 40%) in the data converted by different scientists, resulting in less useful data. This project will investigate a transformative approach that solves the problem at its root, by enabling authors of biodiversity works to directly produce computable data at the time of publication, eliminating the need for subsequent post-publication data conversion. Scientists will be able to directly use the published data in the new format to address grand conservation, environmental, or medical challenges facing humankind today.

This research has great potential to solve the phenotype data production problem at its root. It recognizes that authors make (implicit) ontological commitments when writing a descriptive work and that they are best qualified to interpret the work. Instead of limiting authors to any “standardized” terminology, authors will be provided with a low-barrier, efficient, open-collaboration platform to describe characters as accurately as they wish using an ontology built collectively with other authors working on similar taxa. This process makes authors more aware of term usage in the community and helps the community (including the younger generation of scientists) converge on best practices. The result will be that all character terms included in the descriptive work are documented/defined in the taxon-specific ontology and the descriptions are consequently made semantically clear, and ready for software to harvest computable character data. The software platform to be developed by this project exposes disagreements among authors and usage-based term status in the ontology, and notifies authors of updates and conflicts via a mobile-friendly app. Taking into account user motivation and attribution factors, the project will design, implement, and evaluate the approach from both human social behavior and software usability perspectives, employing recent results from open online collaboration research and cutting-edge usability test techniques (e.g., measuring user stress levels via eye-tracking and pupil dilation). The success of the project is generalizable to other domains and will fundamentally change the way phenotypic characters are documented and used in biological research.

## Project products
### Measurement Recorder
Allows authors to define and reuse characters that involve some measurements, for example, length of perigynium beak, among other ways, may be measured from the summit of achene to the summit of perigynium beak, including the perigynium teeth.  The software will add landmark terms the user needs to define this character and the defined character itself to a shared ontology so others can use these terms or the character for their characters. The goal of the software is to clearly define measurement methods and to encourage reuse and convergence among community users. Demo:  https://www.screencast.com/t/1ujTaypn0f
 

### Description Editor
Shares the same goal as other tools for authors, but its focus is on writing taxonomic/non-measurement character descriptions. It utilizes our CharaParser Web API (https://github.com/biosemantics/charaparser-web) to convert user's character descriptions into a matrix format and add/link the entity and quality terms, or characters, to a given ontology. DE features description templates that are accessible for all users, with the goal to reduce redundant work and promote parallelism in taxonomic descriptions. Demo: https://www.screencast.com/t/NrUHGz0yJ
 

### Character Recorder 
When authors create taxonomic descriptions, they first examine a set of specimens and document their characters in a spreadsheet. The Character Recorder is a novel spreadsheet with ontology support. The user populates a spreadsheet by selecting ontology terms but also have the freedom to use free text constraints. Demo:https://www.screencast.com/t/RX76qyqJVq 
 

### Add a term to an ontology experiment site 
To evaluate different ways to add terms to ontologies, a set of four methods are included in this experiment site, including the wizard we design and implemented. Demo:https://www.youtube.com/watch?v=6oMmKp4G1Js 

## Selected Publications
* Cui, H., Macklin, J.A.,  Sachs, J., Reznicek, A., Starr, J., Ford, B., Penev, L., Chen, H.L., (2018) Incentivizing use of structured language in biological descriptions: Author-driven phenotype data and ontology production. Biodiversity Data Journal 6: e29616. https://doi.org/10.3897/BDJ.6.e29616.

* Cui, H, Zhang, L., Ford, B., Cheng, H-L., Macklin, J., Reznicek, A. Starr, J.  (2020) Measurement Recorder: developing a useful tool for making species descriptions that produces computable phenotypes. Database (Oxford). https://doi.org/10.1093/database/baaa079/5995854  

* Zhang, L., Yang, X., Cota, Z., Cui, H., Ford, B., Cheng, H-L., Macklin, J. Reznicek, A., Starr, J., (2021) Which methods are the most effective to enable novice users to participate in FAIR ontology creation? A usability study. Database (Oxford): The Journal of Biological Databases and Curation. DOI: https://doi.org/10.1093/database/baab035

* Cui, H., Ford, B., Starr, J., Zhang, L., Reznicek, A., & Macklin, J. (submitted 2021) A survey of biologists’ attitude towards using ontologies to make the phenotypic data computable at the time of publication. Database (Oxford): The Journal of Biological Databases and Curation.
 

**To sign up to help us evaluate the software prototypes or become a project advisor, please access**
**https://docs.google.com/spreadsheets/d/1dt7gwxlrJDNz83LEEwDvV-KfvAZg7l6wi6jeRH6AhVk/edit?usp=sharing**

Contact hongcui@email.arizona.edu for more information or to share ideas.
