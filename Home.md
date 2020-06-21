## What's needed to make it production ready

* Improve the configuration system
  * Parameters should have sensible default values
  * All the parameters that can be inferred or calculated should be inferred or calculated (i.e. the specfile path)
* Remove GUnicorn
  * It is not needed by modern application framework and the scaling will be handled by kubernetes
* Use ultra fast libraries
  * Replace the default event with UVLoop
  * Replace default json with ujson
* Create a nice template
  * Cookiecutter (?)
  * Only the name of the app should be required
