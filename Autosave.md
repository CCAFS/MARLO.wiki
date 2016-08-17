**This functionality MARLO helps to temporarily save the progress the user made ​​on a form of the platform.**

## Functionality

- When the user makes changes to a form with information in a short time (15 seconds) save the form information, the system notify the user that the information is temporarily stored.
<p align="center">
  <img src="https://s3.postimg.org/84ur1tb7n/image.png" width="800" />
</p>

* When the changes are made, the form is in version "draft" 
<p align="center">
  <img src="https://s4.postimg.org/u7bw3cc2l/image.png" width="500" />
</p>

- The user can discard the changes.
<p align="center">
  <img src="https://s4.postimg.org/nxf37g4n1/image.png" width="500" />
</p>

- The system notifies you that changes have been discarded.
<p align="center">
  <img src="https://s3.postimg.org/tha0rio7n/image.png" width="500" />
</p>

***

## Technical scheme.

The system auto save works with reading and writing JSON files.

### Script file
The file is created by a "Request" AJAX that shoots 15 seconds after the user makes changes a form of the platform.
<p align="center">
  <img src="https://s3.postimg.org/qt6fl4otv/image.png" width="500" />
</p>

The AJAX function is configured in the file autosave.js (src / main / webapp / js / global /)
<p align="center">
  <img src="https://s4.postimg.org/63cx833b1/image.png" width="300" />
</p>

which validates if any component of the form made ​​any changes to activate the timer (15 seconds) to send a "request" AJAX calling AutoSaveAction.java as parameter for all components of the form with your information stored serialized manner.
<p align="center">
  <img src="https://s3.postimg.org/7mcpg7j6b/image.png" width="300" />
</p>

the role of AutoSaveAction.java be converted into JSON file information sends the "Request" AJAX, the files will be stored in thefolder / home /uroot/ tempfiles / and file naming is: id_model_crp_section.json.These variables will be within all form with auto save.

<p align="center">
  <img src="https://s4.postimg.org/5fo43vbv1/image.png" width="300" />
</p>

### Reading file.
<p align="center">
  <img src="https://s4.postimg.org/sugh1zxj1/image.png" width="300" />
</p>

Before loading the original form information, the system checks if the form contains a JSON file, if it containsinvokes the class AutoSaveReader.java to read the file and load on the form.
<p align="center">
  <img src="https://s4.postimg.org/hukooptjh/image.png" width="300" />
</p>

