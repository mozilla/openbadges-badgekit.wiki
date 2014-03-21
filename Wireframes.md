***

Note: latest ux/ui posted to [wiki/UI Mockups](https://github.com/mozilla/openbadges-badgekit/wiki/UI-Mockups)

***


* [Overview](#head1)
* [Landing and Sign On](#head2)
* [Directory](#head3)
* [Account Settings](#head4)
* [Build](#head5)
* [Build Visual](#head8)
* [Assess](#head6)
* [Levels / Milestones](#head7)
* [Help](#help)
* [User Roles & Issuer Settings](#usersettings)

# <a name="head1">Overview</a>
Here is the most up-to-date wireframes for Badgekit.org. As we make modifications, edits and iterations we will edit this wiki so that it reflects the most recent thinking. 

These first wireframes give a brief overview of the entire flow, from badge creation to assessment.

## Act 1 - Create a new draft

![badgekit-flow_directory](https://f.cloud.github.com/assets/53411/1767170/4fc66466-6750-11e3-8f6f-09989692a19a.png)
![badgekit-flow_add new](https://f.cloud.github.com/assets/53411/1767168/4fc38f98-6750-11e3-929c-4fbc86029dcd.png)
![badgekit-flow_added to dir](https://f.cloud.github.com/assets/53411/1767169/4fc55738-6750-11e3-839b-0085793bcdb4.png)
![badgekit-flow_name it](https://f.cloud.github.com/assets/53411/1767179/5e57e18a-6750-11e3-927f-4d459ee072bf.png)
![badgekit-flow_add info-05](https://f.cloud.github.com/assets/53411/1767178/5e56d8b2-6750-11e3-9600-66a493442f8b.png)

## Act 2 - Define and Publish

![badgekit-flow_enter studio](https://f.cloud.github.com/assets/53411/1767193/a54b8d76-6750-11e3-910b-da70ad1a5ed6.png)
![badgekit-flow_nav studio](https://f.cloud.github.com/assets/53411/1767197/a54d9d0a-6750-11e3-800e-5c30fbf1f6f4.png)
![badgekit-flow_add info-08](https://f.cloud.github.com/assets/53411/1767194/a54beb72-6750-11e3-8fea-112b94225fe0.png)
![badgekit-flow_finish badge](https://f.cloud.github.com/assets/53411/1767195/a54d2cb2-6750-11e3-8880-cc2d176dedff.png)
![badgekit-flow_publish](https://f.cloud.github.com/assets/53411/1767198/a54fb20c-6750-11e3-9425-8ca8419d7ffb.png)

## Act 3 - Monitor badge activity in directory

![badgekit-flow_updted in directory](https://f.cloud.github.com/assets/53411/1767255/4ddbce10-6751-11e3-8901-086886c9c1a2.png)

 - note: Most issuers will display available badges using the API or an embed widget. Action menu could offer link or embed to display a single badge. Discuss top here: #60

![badgekit-flow_meanwhile](https://f.cloud.github.com/assets/53411/1767252/4dcc6542-6751-11e3-8e25-d66ca7fc6867.png)
![badgekit-flow_status](https://f.cloud.github.com/assets/53411/1767254/4dcf20c0-6751-11e3-8456-f0dfa676fc48.png)

next in this flow would be [Assess below](https://github.com/mozilla/openbadges-badgekit/wiki/Wireframes#wiki-head6)


# <a name="head2">Sign On</a>
![badgekit-login](https://f.cloud.github.com/assets/535012/1729184/d0dedc98-62bb-11e3-9646-19cdefb44d5f.png)

# <a name="head3">Directory</a>

## Templates (First Use)
 - Would be great to have groups. "Moz spring collection" ... "Our orgs"

![badgedirectory-wireframes_1st view](https://f.cloud.github.com/assets/53411/1745549/b1695d00-642f-11e3-9a86-884a8a7a2968.png)

## Drafts
 - Includes Create New Button

![badgedirectory-wireframes_drafts](https://f.cloud.github.com/assets/53411/1745551/b9279f98-642f-11e3-8bd5-2007ae32807f.png)

## Published
 - Includes metrics and all the actions
 - Share would offer embed code and link to share with potential earners. 
 - Top of view includes link to info on how to share the whole bunch of badges.

![badgedirectory-wireframes_published](https://f.cloud.github.com/assets/53411/1745554/d1178c44-642f-11e3-9628-ea055f8d7bc1.png)

## Sort
 - Sort list of badges below

![badgedirectory-wireframes_sort](https://f.cloud.github.com/assets/53411/1745563/eb5b190e-642f-11e3-841d-b7b7b4bb6054.png)

## Actions
 - Summary of all actions available on badges

![badgedirectory-wireframes_actions](https://f.cloud.github.com/assets/53411/1745565/f2cb5956-642f-11e3-9513-3a207938e1ec.png)

## Mini Metrics
 - Stats and sparklines. maybe revealed on menu:hover

![badgedirectory-wireframes_mini metrics](https://f.cloud.github.com/assets/53411/1745567/f99a9d6e-642f-11e3-9270-24bf62d0e36e.png)

## Preview
 - preview of a draft, template, or published badge. 
 - permalink would be nice to share a draft for a viewer among collaborators. 

![badgedirectory-wireframes_preview](https://f.cloud.github.com/assets/53411/1745575/0df311b0-6430-11e3-8afe-3d94785d6a29.png)

## Applications
 - queue of applications. 

See [Assess wireframes below](#wiki-head6)

## Awarded
 - list of awardees

![badgedirectory-wireframes_awarded](https://f.cloud.github.com/assets/53411/1745583/193e8d92-6430-11e3-897c-00bf6ee8f800.png)

## Archived 
 - much like published, but fewer actions on badges


![badgedirectory-wireframes_archived](https://f.cloud.github.com/assets/53411/1745586/1ecb642e-6430-11e3-9c6c-49639f948ece.png)


# <a name="head4">Account Settings</a>

![badgekit-settings_2](https://f.cloud.github.com/assets/535012/1745555/d4621d92-642f-11e3-9215-cd3752fd3fbe.png)

# <a name="head5">Build</a>

Learn more about Build [here](https://github.com/mozilla/openbadges-badgekit/wiki/BadgeKit:-Build)
## Main page / / / 
Provides a non-linear approach to building a badge. 
 - Borders on the visual-metaphor-as-menu could indicate progress.
 - A couple of strong examples would be very helpful.

![badgestudio-wireframes-v3_navigate](https://f.cloud.github.com/assets/53411/1770408/3382e21a-678d-11e3-8c8a-ab6b1cfa056c.png)

## Description  / / / 
 - Core info required by the spec
 - I've split description 
 - i would lock these elements after a badge is published

![badgestudio-wireframes-v3_info-desc](https://f.cloud.github.com/assets/53411/1769537/0ab31480-6775-11e3-839b-e03a9757c000.png)


## Options  / / / 
 - Includes options to facilitate badgekit (e.g. groups)
 - Includes options that could be elevated later into the spec (e.g. time)
 - Note sure if @carlacasilli wants Limits or Unique
 - I wouldn't lock these items after a badge is published

![badgestudio-wireframes-v3_info-options](https://f.cloud.github.com/assets/53411/1769536/0ab2d0ec-6775-11e3-9e3d-d124b68c41a0.png)

## Criteria  / / / 
 - Enables more granular criteria
 - Each bit of criteria has some info attached
 - Issuer can set more flexible overall requirements

![badgestudio-wireframes_criteria](https://f.cloud.github.com/assets/53411/1786166/1774f6ee-68f0-11e3-9b14-0d2eb1abbc38.png)

## Menu / / / 
 - Collapses nav filters of directory into hamburger
 - Should this link back to visual metaphor instead

![badgestudio-wireframes-v3_menu](https://f.cloud.github.com/assets/53411/1769538/0ab56fbe-6775-11e3-9fc8-2fe85e28d825.png)

## Visual / / / 
 - Visual side of things still needs more exploration
 - Wireframes coming sooon...


## Publish / / / 
 - Final preview

![badgestudio-wireframes-v3_publish](https://f.cloud.github.com/assets/53411/1769539/0ab655b4-6775-11e3-8839-695287fa4396.png)

# <a name="head8">Build Visual</a>

Design a badge visuals. 

## Navigate

![badgestudio-viz_navigatepng](https://f.cloud.github.com/assets/53411/2054736/ec713f7a-8ab9-11e3-9181-51a67613e6f7.png)

## Shape & Background

![badgestudio-viz_backgroundpng](https://f.cloud.github.com/assets/53411/2054737/ec764e98-8ab9-11e3-83f0-8aa4d387dbb8.png)

## Text

![badgestudio-viz_textpng](https://f.cloud.github.com/assets/53411/2054731/e9f2b5da-8ab9-11e3-8ed3-0b64334ab3bb.png)

## Banner

![badgestudio-viz_bannerpng](https://f.cloud.github.com/assets/53411/2054732/ebb82274-8ab9-11e3-9773-661d658af912.png)

## Image

![badgestudio-viz_imagepng](https://f.cloud.github.com/assets/53411/2054729/e9ebbb18-8ab9-11e3-8b10-f0a1e596a32f.png)

## Image disabled

![badgestudio-viz_images-disabledpng](https://f.cloud.github.com/assets/53411/2054730/e9ed546e-8ab9-11e3-8181-5fcc3ffc3378.png)

## Icon

![badgestudio-viz_icon-1png](https://f.cloud.github.com/assets/53411/2054733/ebbe5c3e-8ab9-11e3-99ae-6488d0cbdd8f.png)

## Icon select

![badgestudio-viz_icon-2png](https://f.cloud.github.com/assets/53411/2054735/ebcaf1e2-8ab9-11e3-92f6-2029c03c362e.png)

## Icon adjust

![badgestudio-viz_icon-3png](https://f.cloud.github.com/assets/53411/2054728/e9eacc08-8ab9-11e3-88d3-fb25671b4074.png)

## Color

![badgestudio-viz_colorpng](https://f.cloud.github.com/assets/53411/2054734/ebc133fa-8ab9-11e3-89df-bb42ef39b993.png)










# <a name="head6">Assess</a>

Learn more about Assess [here](https://github.com/mozilla/openbadges-badgekit/wiki/BadgeKit:-Assess)
![badgeassess-wireframes_applications](https://f.cloud.github.com/assets/53411/1778614/fe2c1d16-6836-11e3-9df0-a134d90cbf77.png)

## Sort - Applicants

![badgeassess-wireframes_by applicant](https://f.cloud.github.com/assets/53411/1778667/ae0100a8-6837-11e3-8a33-c32d6840e284.png)

## Sort - Date

![badgeassess-wireframes_by date](https://f.cloud.github.com/assets/53411/1778665/a7fb5aa0-6837-11e3-9a0c-199aa2195272.png)

# <a name="head7">Levels</a>

* **This system is still TBD**

There are two sides to a Level:
* Level Badge - a meta badge of sorts, automatically queued or issued after someone earns points associated with support badges
* Support Badge - a badge that fulfill the Level's Criteria
* Note: these names are not final

## Define Level in BadgeKit Studio

![badgestudio-levels_navigate](https://f.cloud.github.com/assets/53411/1879891/8c378580-7950-11e3-9528-537893be3f36.png)

## Level Badge
* Define Level Badge

![badgestudio-levels_level badge](https://f.cloud.github.com/assets/53411/1879892/8c37b9c4-7950-11e3-9975-cb7a2b7aa270.png)


## Level Support Badge
* Set Level points to a standard badge to support Levels 

![badgestudio-levels_levels step](https://f.cloud.github.com/assets/53411/1879890/8c372b08-7950-11e3-97bf-8346990eb2cb.png)


## Applicant Level Progress
* Mentor/Assessors view of Badge Applicants and their progress toward Levels
* MVP!!

![badgestudio-levels_applicants](https://f.cloud.github.com/assets/53411/1879889/8c22852c-7950-11e3-953b-b2478f47bd60.png)


# Help

## Help landing page

![help landing](https://f.cloud.github.com/assets/53411/1942955/023dabcc-7fa2-11e3-89c7-26c25e65df7e.png)

## Help Article
![help article](https://f.cloud.github.com/assets/53411/1942496/271cae8c-7f9a-11e3-9b71-4fd21d19d342.png)


# <a name="usersettings">User Roles & Issuer Settings</a>

## Admin Overview

![badgekit-set_admin overview](https://f.cloud.github.com/assets/53411/2413515/2f70fc80-aadf-11e3-89a5-1b3a187cd260.png)

## Issuer Profile

![badgekit-set_issuer profile](https://f.cloud.github.com/assets/53411/2413529/3cb6ceec-aadf-11e3-821e-f0aa474cdbef.png)

## Program Profile

![badgekit-set_program profile](https://f.cloud.github.com/assets/53411/2413532/490997ce-aadf-11e3-9aa0-78de6344092f.png)

## Program Users

![badgekit-set_program users](https://f.cloud.github.com/assets/53411/2413539/561ec858-aadf-11e3-981c-fe931fa3ddb7.png)

## Add or Edit User

![badgekit-set_program user single](https://f.cloud.github.com/assets/53411/2413543/6194bcce-aadf-11e3-8af5-8e364dc0b167.png)

## User Profile

![badgekit-set_user profile](https://f.cloud.github.com/assets/53411/2413550/72746922-aadf-11e3-9f00-59ba86e097f1.png)

## Issuer Participants

![badgekit-set_program partiicipants](https://f.cloud.github.com/assets/53411/2413561/823221e2-aadf-11e3-8b8b-7da872fb0a74.png)

