# Test plan

## 1. Testing scope
1. **regression and system testing** - automated frontend tests with Robot Framework & SeleniumLibrary (possibly Selenium IDE and/or Katalon for Chrome & Firefox): login & logout, links validation aka blog pages links are working (scripted)
2. **regression & system testing** - automated backend testing with robotframework & SeleniumLibrary: add new user, delete a previously created new user
3. **manual testing**: blog search functionality (scripted)
4. **exploratory testing** (hands on, unscripted and/or based on checklists) - in order to "learn" the blog's features and behaviour

## 2. Test techniques: scenario testing, risk testing, flow testing

## 3. In Scope

_**Quality Criteria Categories**_
1. **Compatibility**: 
* Application Compatibility
* Resource Usage
2. **Installability**: How easily can it be installed onto its target platform(s)?
* _System requirements_: Does the product recognize if some necessary component is missing or insufficient?
* _Configuration_: What parts of the system are affected by installation? Where are files and resources stored?
* _Uninstallation_: When the product is uninstalled, is it removed cleanly?
* _Upgrades/patches_: Can new modules or versions be added easily? Do they respect the existing configuration?
* _Administration_: Is installation a process that is handled by special personnel, or on a special schedule?
3. **Development**: How well can we create, test, and modify it?
* _Supportability_: How economical will it be to provide support to users of the product?
* _Testability_: How effectively can the product be tested?
* _Maintainability_: How economical is it to build, fix or enhance the product?
* _Portability_: How economical will it be to port or reuse the technology elsewhere?
* _Localizability_: How economical will it be to adapt the product for other places?


## 4. Tools used:
1. minikube
2. Jenkins
3. kubectl
4. helm
5. Robotframework with SeleniumLibrary
6. Selenium IDE for Chrome & Firefox

## 5. Test suites
* Backend - API
1. Valid login as admin & user
2. Invalid login
3. Create user
4. List user
5. Delete User
* Frontend
1. Post a comment
2. Access (be able to see/read) the comment as a non-logged in user
3. Delete the comment
4. Links working