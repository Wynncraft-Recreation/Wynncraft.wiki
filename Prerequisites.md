## Technical Requirements
Wynncraft uses little to no server resources when running as most of its reading and writing is done directly to the PostreSQL database via SQL statements. That being said, minimum server requirements are recommended for the PaperMC server software outlined below in the recommended server requirements.

With this in mind, the requirements for the PostgreSQL database can be found [here](https://www.postgresql.org/docs/15/install-requirements.html) and should be version 15 or above. The main unmentioned requirements for the database are that you can remotely have a connection to the database via a valid connection URI.

## Recommended Server Requirements
- PaperMC server software version 1.21-1.21.3
- As per the [PaperMC documentation](https://docs.papermc.io/paper/getting-started) for technical requirements
  - Java Version: Java 21 (for Minecraft 1.20.x)
  - RAM/Memory: 4GB-6GB Minimum
  - CPU: Intel i5, Intel i7, Xeon, or greater depending on the plugins the server is hosting
  - Storage Space: 24GB or greater
  - OS: Windows or a suitable Linux Distribution that can both install Java and run the official PaperMC server software or a PaperMC fork that contains the Kyori Adventure Library
  - Network: 50MB/s or greater for download and 10MB/s or greater for upload

## Plugin Requirements
Nothing but a PostgreSQL 15 database, a PaperMC server, and the plugin!