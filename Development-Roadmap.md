## Roadmap for inclusion of pysynphot in astropy

* fork pysynphot from existing svn astrolib repository and import into github (complete)
* port and curation of existing pysynphot test suite (1 FTE week)
  - modify pysynphot to use astropy installation infrastructure
  - separate STScI interface specific tests from lower level unit tests
  - augment the existing test suite 
* python 3 support via 2to3 conversion script (1 FTE month)
* convert to using astropy units (1 FTE month)
* convert to using astropy models (1 FTE month)
* API publication and discussion with astropy (2 FTE months)
  - requirements gathering
  - API design
  - API implementation
  - review and test
* new graph definition system and configuration parser (2 FTE months)
* merge pysynphot into the astropy core (3 FTE weeks)
  - installation
  - documentation updates and enhancement
