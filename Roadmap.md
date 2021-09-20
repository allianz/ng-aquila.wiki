# Roadmap 

With the Roadmap we want to provide a general overview what we are working on and what is planned for the future.
The list below is ordered by priority. We are regularly evaluating the current priorities so things might change. When a feature or fix is done it will be shipped in the next release which usually happen once a week.

# Roadmap 

**We want to build a high-quality library that users trust**

## Roadmap and current development
### Current development

#### New dropdown UI
Enhanced dropdown that provides a better UX for long multi-select use cases.

#### Squash bugs 🐞 
During the vacation phase and during the Angular 12 update the number of bugs increased. We want to significantly reduce the number of bugs again.


### Roadmap

#### Time Schedule component
An extension of the date picker to allow for scheduling meetings. 

#### Design update
There are several enhancements to the global design (Az internal), which we need to implement.

#### Improve shadow DOM support
You can already use Aquila components within a shadow DOM. There are, however, some cases that are not trivial to setup (e.g., popovers) and we still have some edge cases with bugs. With this initiative we want to make usage of Angular NDBX with shadow DOM use cases easier.

#### Angular 13 update
Update to Angular 13, which is estimated to land around November (tbc). With this switch we will provide the libraries through ivy instead of view engine. 

#### Remove technical debt when IE11 and view engine are removes (Angular 13 update)
With Angular 13 IE11 support will be dropped and also view engine support. With this we need to clean up any code that was needed because of IE11 or view engine compatibility. 

#### Accessibility improvements
Currently an accessibility check is on-going. With this item we want to reserve some time to improve any accessibility topics we might still have. 

#### Increase automation
Automate housekeeping tasks like updating dependencies or performing an npm audit. Automate the release for ng-aquila further. 


