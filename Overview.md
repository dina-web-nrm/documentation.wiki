**<span style="color: #dd0000;">WORK-IN-PROGRESS: NEW DINA-IRIS PROJECT PLAN IS IN THE PROCESS OF BEING FORMALLY ACCEPTED.</span>**

The DINA-project aims to create a collection management system for natural history museums. The project operates on three levels:

1) DINA-IRIS for creating a system for the Swedish Museum of Natural History (NRM).
2) DINA-SE for creating a system for Swedish natural history museums.
3) DINA internationalö for creating a system whcih could be used by any natural history museum around the world.

This manual gives an overview of the DINA-Web collection management system. It will include things like

- Goals of the system
- Principles governing the development and use of the system

# Goals

- **Primary goal: DINA-Web makes collection management effective.** Collection management can include managing new accessions, specimen digitization, collection reorganization and maintenance, yearly reporting, loans and other transactions.
- Secondary goal: DINA-Web makes collection data accessible for research.

- Includes
   - Zoological collections
   - Botanical collections
   - Geological collections
   - Paleontological collections
   - Observation records (?)
   - Living collections (by Edinborough)
   - Molecular data (by seqDB)

# Principles

- Usable by major Swedish museums, and other partners as agreed.
- Web-based: Works with modern web browsers, without requiring additional plugins.
- Open source: All source code and manuals made within the project is published online and licensed as open source. [Preferred licenses](https://dina-web.net/licensing.html)
- Modular service-oriented architecture: DINA is an evolving ecosystem composed of independent modules built in different technologies that communicate by RESTful JSON-API's. Modules are packaged into Docker-containers, which could be self-hosted if needed. The design is intended to facilitate module-independent and distrubuted development, and re-use of the modules.
- Supports several languages: UI will be in both English and Swedish, adding additional languages is possible.
- Project uses agile development methods, which aim for fast deployment using simple solutions, iterative development based on user feedback, and continuous improvement.
- Modern guidelines for IT and data security and software design are followed.

# Deliverables

- Continuous development of the system 
- Long-term development and deployment plan
- User manual and technical documentation
- Training for users