This page details some of the many resources and utilities you may find helpful when working with BadgeKit and Open Badges generally. Some of these tools will not be relevant to you if you are using BadgeKit because it does lots of the work for you! However, you may find useful links below if you are building a badging system with the BadgeKit APIs or implementing anything within the Open Badges framework.

For introductory information about Open Badges: http://openbadges.org/

For information about BadgeKit: https://www.badgekit.org/

*This list is a work in progress and will continue to be developed.*

### Building Badges

Have a go at building a badge using Badge Lab:
https://badgelab.herokuapp.com/

Also see the tutorial:
https://badgelab.herokuapp.com/tutorial/89163

Browse the Badge Lab source code:
https://github.com/toolness/badgelab

### Validation

Open Badges Metadata Validator:
http://validator.openbadges.org/

Each badge is defined using an _assertion_. If you are using BadgeKit to define and design your badges, you may not need to build assertion data manually, although you will deal with the contained data items if you use the BadgeKit APIs to retrieve badge information. If you are building a system in which you need to define a badge assertion, save yourself and your team a potential headache and validate the data before you deploy it. 

See the GitHub docs for more information on the validator: 

https://github.com/mozilla/openbadges-validator-service

https://github.com/mozilla/openbadges-validator

You can view the assertion specification here:
https://github.com/mozilla/openbadges-specification/blob/master/Assertion/latest.md

### Testing

Badge Test:
http://badgetest.herokuapp.com/

Badge Test is a utility you can use to issue badges to the Backpack instance of your choosing. 

See the GitHub docs for more information: 
https://github.com/stenington/badgetest 

...and the _How To_ for instructions on using the tool: 
https://github.com/stenington/badgetest/wiki/How-To

### Baking

Baked badges are image files with badge assertion data embedded in their metadata.

This command line tool is an Open Badges image baking library that works with PNGs and SVGs:
https://github.com/mozilla/openbadges-bakery

The following Web tool also bakes badges using the URL of a badge assertion: 
http://backpack.openbadges.org/baker

GitHub repo for Web front-end for the bakery tool:
https://github.com/mozilla/openbadges-bakery-service

### Verifying

The Open Badges verifier is a tool for verifying recipients of Open Badges. The verifier facilitates extracting data from baked badges so that the earner can be verified:
https://github.com/mozilla/openbadges-verifier

### Displaying

Open Badges Backpack repos on GitHub:

https://github.com/mozilla/openbadges

https://github.com/mozilla/openbadges-backpack

### Understanding and Using BadgeKit/ the API

This repo is for the BadgeKit Web app - it works in conjunction with the API:
https://github.com/mozilla/badgekit-api

Check out the BadgeKit tutorial for an overview of using the hosted private beta version:
https://github.com/mozilla/openbadges-badgekit/wiki/BadgeKit-Tutorial

See the API Introduction to see how you can build on top of BadgeKit:
https://github.com/mozilla/openbadges-badgekit/wiki/BadgeKit-API-Introduction

The guide to using BadgeKit API takes you through the steps you need to get started accessing the API endpoints:
https://github.com/mozilla/badgekit-api/wiki/Using-BadgeKit-API

If you want to create a self-hosted instance of BadgeKit, see the guide:
https://github.com/mozilla/openbadges-badgekit/wiki/BadgeKit-Self-Hosting-Guide

If you're having trouble getting your own instance of BadgeKit working, see the troubleshooting guide:
https://github.com/mozilla/openbadges-badgekit/wiki/Troubleshooting-BadgeKit

If you want to use the User API to manage BadgeKit user accounts, see the guide:
https://github.com/mozilla/openbadges-badgekit/wiki/Badgekit-User-API

Read through the glossary if you're struggling with any of the terms or concepts Open Badges and BadgeKit use:
https://github.com/mozilla/openbadges-badgekit/wiki/Glossary

Watch our BadgeKit webinar trainings for a full walk-through of the tools:
http://www.youtube.com/watch?v=gXhmMcXSysw
http://www.youtube.com/watch?v=uvz-chEpi7Q

Get answers to some of the most frequently asked questions in the BadgeKit Help section:
https://badgekit.org/help

For a general overview of BadgeKit, see the MozillaWiki page:
https://wiki.mozilla.org/Badges/badgekit

### Understanding and Using Open Badges

Getting Start with Open Badges on MozillaWiki:
https://wiki.mozilla.org/Badges/GetStarted

Badge issuing API (can be used to let earners to add an issuer's badges to their backpack):
https://github.com/mozilla/openbadges/blob/development/docs/apis/issuer_api.md

Issuer Onboarding on MozillaWiki:
https://wiki.mozilla.org/Badges/Onboarding-Issuer

Badge Displayer API (can be used to retrieve badge listings):
https://github.com/mozilla/openbadges/wiki/Displayer-API

Displayer Onboarding on MozillaWiki:
https://wiki.mozilla.org/Badges/Onboarding-Displayer

Read the Open Badges blog to keep up with developments:
http://openbadges.tumblr.com/

### Getting Involved

You can get involved in the Open Badges projects in a number of ways (including through the GitHub repos listed above). 

* For general discussions about Open Badges Development: https://github.com/mozilla/openbadges-discussion

* Check out the Open Badges community site: http://community.openbadges.org/

 * ...and source: https://github.com/mozilla/community.openbadges.org

* Join the Community Google Group: https://groups.google.com/forum/#!forum/openbadges

* Join the Dev Google Group: https://groups.google.com/forum/#!forum/openbadges-dev

* Chat to the Open Badges team directly on IRC in the #badges room.

* Email questions directly to badges@mozillafoundation.org and a member of the team will follow-up directly.

* Follow or tweet the Open Badges team [@OpenBadges](https://twitter.com/OpenBadges).

