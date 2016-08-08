# Versioning

Each part of yadoms follow a version engine.

## Yadoms versioning

Yadoms is versioned as following: XX.YY.ZZ where:
* XX is the major version of Yadoms
* YY is the minor version of Yadoms
* ZZ is the revision number of Yadoms

##Plugin / Widget / Script interpreters versioning

Each extension is versioned as following: XX.YY where:
* XX is the major version of the component
* YY is the minor version of the component
* ZZ is the revision number of the component

##Release type

All components can have 3 release type:
* **Beta**: this release type is used near the end of the development. Users can begin testing it but software is un-stable. New functionalities can be added or removed at any time.
* **Release Candidate**: Development phase is finished. Users can install it and use as is. Tickets that indicates bugs are welcome.
* **Stable**: This version has been fully tested, main bugs are corrected and Yadoms team has validated it.

##Which Release type choose for your plugin / widget / script interpreter ?

When your are participating to yadoms development (Thanks !!), You must choose your release type.

At the begining of your component, your first delivery is under Beta version.

When you make some correction from your Beta, you can stay in Beta version increasing the minor version number or go to Release candidate at the same minor version number if there is no relevant opened tickets.

When there is no more tickets notices by the community after a little period, you can go to Stable version.

![](images/application_lifeCycle.png)

As an example, you can follow all steps in annotated life cycle above.

![](images/application_lifeCycleSample.png)
