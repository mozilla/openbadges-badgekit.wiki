BadgeKit supports various parts of the badging process, from creating badges to assessing applications for them and ultimately issuing them. Badge creation is made easy using templates and drafts, so you can work on badges at your own pace and involve colleagues in the process. Assessors can review badge applications and make awarding decisions by referring to badge criteria or rubrics.

This tutorial is aimed at helping people to use the BadgeKit app (using a self-hosted instance or hosted private beta account) at [BadgeKit.org](http://badgekit.org). The app provides an admin user interface for badge issuing personnel (i.e. people who create and assess badges).

If you're a developer and want to work with BadgeKit, see the following resources:
* [Self-Hosting Guide](https://github.com/mozilla/openbadges-badgekit/wiki/BadgeKit-Self-Hosting-Guide)
* [BadgeKit API Introduction](https://github.com/mozilla/openbadges-badgekit/wiki/BadgeKit-API-Introduction)
* [Using BadgeKit API](https://github.com/mozilla/badgekit-api/wiki/Using-BadgeKit-API)
* [Assessment with BadgeKit](https://github.com/mozilla/openbadges-badgekit/wiki/Assessment-with-BadgeKit)

The [BadgeKit Glossary](https://github.com/mozilla/openbadges-badgekit/wiki/Glossary) provides clear definitions of any badging terms you are unsure of. For answers to some Frequently Asked Questions about BadgeKit, visit the [BadgeKit Help section](https://badgekit.org/help).

### Contents
* [Login](#login)
* [Badges](#badges)
 * [Templates](#templates)
   * [Sharing](#sharing)
 * [Drafts](#drafts)
 * [Published](#published)
 * [Archived](#archived)
 * [Create New](#create-new)
* [Editing Badges](#editing-badges)
 * [Description](#description)
 * [Options](#options)
    * [Types and Categories](#types-and-categories)
    * [Standards Alignment](#standards-alignment)
 * [Criteria](#criteria)
 * [Milestone](#milestone)
 * [Visual](#visual)
* [Applications](#applications)
 * [Pending](#pending)
 * [Review](#review)
* [Account Settings](#account-settings)
* [Account Context](#account-context)
* [Additional Info](#additional-info)

## Login

Login to BadgeKit to begin. When you click Log In you will be prompted to sign in using Mozilla Persona - if you do not have a [Persona](http://www.mozilla.org/en-US/persona/) account, create one now.

![BadgeKit Directory Templates](https://cloud.githubusercontent.com/assets/6666370/2821480/a90b8344-cf06-11e3-8e7e-8823750f5a0c.png)

Once logged in you will see your BadgeKit directory. Here you can access your badges, including drafts and templates.

Using the menu items, you can manage badges and applications, access help information and administer your account settings.

![BadgeKit Badges Menu](https://cloud.githubusercontent.com/assets/6666370/2757252/e0b08f30-c982-11e3-9bd7-3635ac66a71d.png)

## Badges

The Badges menu provides quick links to badge templates and drafts, published badges and archived badges. You can start creating a new draft badge or template straight away. Notice that in each part of the directory, you can sort your badges in various ways to help find what you are looking for.

As you will see throughout this tutorial, BadgeKit models both badge templates and draft badges. We will explore more about these concepts as we go along. The following diagram provides a handy overview of the badging lifecycle - you may wish to refer to this when you start using BadgeKit.

![Badge Lifecycle](https://f.cloud.github.com/assets/53411/2347701/9988a7fc-a54f-11e3-9d73-d6f0a2d1962e.png)

Navigate to your badge _Templates_. 

### Templates

<img src="https://f.cloud.github.com/assets/53411/2347702/998b4f8e-a54f-11e3-9da8-4fcda45a6d39.png" alt="Templates" width="200px"/>

Templates are among the key features in BadgeKit - check out [Templates make Open Badges even more open](http://notebook.ideapublic.org/2014/03/badge-templates/) for an exploration of what templates can bring to badging.

Templates allow you to remix badges, re-using badge elements and speeding up the badge creation process. You can also use templates to work on badges collaboratively. A good way to get started using BadgeKit is to browse some of the templates you see listed. Click _View_ to see the details for a template and _Edit_ to reconfigure these details yourself. When you begin creating your own badges, the templates can provide a helpful starting point. Think of a template as a badge stencil or cookie-cutter - you use it to create a draft badge.

For example, you might create a template based on the type of skill the badge represents, such as soft-skills or achievements. Or you might create a template for a particular subject, such as art or science. With a template you only need to define those fields you plan on re-using, unlike a finished badge in which your data needs to be complete.

![BadgeKit Directory Sort](https://cloud.githubusercontent.com/assets/6666370/2757311/4de7828e-c983-11e3-9e5f-97194072cca2.png)

When you approach the task of creating a new badge, you can either base it on an existing template or create a new template by clicking _Start_. You will then be able to use the template ingredients in future badges. View and edit some of the templates you see now.

To create a new draft badge based on an existing template, click _Use_. You can then edit the details and save your new draft. 

Later we will look at badge editing in more detail.

#### Sharing

BadgeKit facilitates collaborative badging - a key feature in this regard is the ability to share templates between systems. From the _Templates_ directory, click to _View_ a badge and switch to the _Action_ tab.

![Share Action](https://cloud.githubusercontent.com/assets/6666370/3066171/a77645d4-e26e-11e3-861d-9d26372abf60.png)

_From the Action tab you can also edit, use or delete the template._

You will see a URL you can copy to import the template into a different system. Once you have copied the URL, switch systems, selecting the one you want to import the template into. Once in the other system, navigate to the _Templates_ directory again. You will see the _Import a template_ button near the top of the directory:

![Import Template Button](https://cloud.githubusercontent.com/assets/6666370/3066196/31408a2c-e26f-11e3-8c1b-b35cfbfc2cd4.png)

When you click the button a pop-up will appear - paste your share URL in there.

![Import Popup](https://cloud.githubusercontent.com/assets/6666370/3066217/911eaab4-e26f-11e3-91f9-b4aaad4562ae.png)

Click _Import_ and the template will now appear in your _Templates_ directory.

Now let's look at draft badges - use the _Badges_ menu to browse yours now.

### Drafts

<img src="https://f.cloud.github.com/assets/53411/2347703/998b8756-a54f-11e3-8637-7b212f79b0b7.png" alt="Drafts" width="200px"/>

Creating a new badge can take time and, as with templates, you may want to involve your colleagues in the process. Draft badges allow you to work on badges at a pace that suits you, adding and editing elements as you go along. You can share a draft badge for input from other people and don't need to publish it until you're completely happy with it.

![BadgeKit Directory Drafts](https://cloud.githubusercontent.com/assets/6666370/2793369/8be9bbbc-cbde-11e3-9f00-011f622f9db5.png)

The following diagram represents the badge creation process in BadgeKit, from template, to draft and finally published badge:

![The Birth of a Badge](https://f.cloud.github.com/assets/53411/2347706/998d3998-a54f-11e3-92b8-84cab2776e1c.png)

_You do not need to follow this badge creation process - you can alternatively publish a new badge from a template or start a new draft badge without a template._

You will see some initial draft badges in the Drafts section in BadgeKit. Here you can _View_ and _Edit_ draft badges, or create a new draft by clicking _Start_.

Notice that in the directory, or when you choose _View_ for a template, draft or published badge you can access various _Actions_. Actions for draft badges include _Edit_, _Publish_ and _Delete_.

![Draft Actions](https://cloud.githubusercontent.com/assets/6666370/3069248/f900308e-e298-11e3-80cb-33fbda33d7b3.png)

Now browse to _Published_ badges using the menu.

### Published

<img src="https://f.cloud.github.com/assets/53411/2347704/998cd3a4-a54f-11e3-8d16-ce0e2573542b.png" alt="Published" width="200px"/>

Published badges are available to earners - in your own site you can present a listing of published badges which earners can apply for (this is where [BadgeKit API](https://github.com/mozilla/badgekit-api/wiki) comes in). You can use the BadgeKit Web app to publish badges and manage their lifecycles, including reviewing applications for them. Use the links to _Edit_ or _View_ a published badge. 

![BadgeKit Published Badges](https://cloud.githubusercontent.com/assets/6666370/2757395/027aa85c-c984-11e3-8c2f-e710ffec6d87.png)

As you can see, you can also carry out various _Actions_ on a published badge. 

![Published Badge Actions](https://cloud.githubusercontent.com/assets/6666370/2780041/77cad4e0-cb02-11e3-9268-f35968a7bd23.png)

You can issue the badge, copy its content into a new draft badge or archive it. _When a badge is published, you can no longer edit it. BadgeKit will continue to save badges you work on as drafts until you publish, so you can work on them at a pace that suits you. If you want to create a slightly different badge based on a published badge, you can copy it into a new draft and make your changes there, before publishing the new badge._

Copying a badge will start a new draft initially populated with the content of the current badge. You can archive a badge if you no longer want it to be issued.

The _Issue by Email_ option allows you to issue a badge directly to an earner email address. When you issue a badge in this way, BadgeKit will create a new badge instance associated with the earner email. __Note that BadgeKit will not communicate with the earner when you issue a badge. The BadgeKit API will send notification to the issuer webhook when the badge is issued, including the badge assertion URL. At this point you can communicate with the earner in a manner of your choosing.__

Navigate to your _Archived_ badges.

### Archived

<img src="https://f.cloud.github.com/assets/53411/2347705/998ce858-a54f-11e3-8fe6-cb49c110369d.png" alt="Archived" width="200px"/>

As time passes, you may wish to archive badges. When you archive a badge, this stops it being issued to future applicants and also removes it from default display by the API. However, previous earners of the badge can continue to display and share it. 

![Archived Badges](https://cloud.githubusercontent.com/assets/6666370/4409103/115e48b6-44da-11e4-8b2d-bba4f40e779d.png)

When you archive a published badge, you can continue to access the data associated with it using BadgeKit. You can also copy the content of an archived badge into a new draft.

Notice the _Create New_ option in the Badges menu - you can also use this to create a new badge at any time.

### Create New

Whether you create a new draft badge, edit a draft badge or work on a template, you will see the same broad categories in which you define your badge elements. Let's look at these sections in more detail now.

You may find it easiest to start by editing an existing template, as some of the fields will already be filled in.

## Editing Badges

You can give a name to each draft badge or template you work on. BadgeKit will save your edits as you work. Once you are happy with the content of a draft badge, you can _Publish_ straight from the editing area.

![Publish Warning](https://cloud.githubusercontent.com/assets/6666370/3228733/6aaa57ce-f08a-11e3-8868-2e04f95a7677.png)

_Notice that you can't edit a badge once it's published, however you can copy it into a new draft._

A badge includes several ingredients. As you can see, BadgeKit divides the parts of any badge you are working on into a few broad sections: _Description_; _Options_; _Criteria_; _Milestone_; _Visual_. You can access each of these using the tabs you see while editing.

The information displayed throughout the editing area provides additional guidance on the data items that make up a finished badge.

Let's look at each of the sections in turn, starting with the badge _Description_.

### Description

![Badge Description Editing](https://cloud.githubusercontent.com/assets/6666370/3014237/45f25526-df55-11e3-8ddb-0cf3276cd116.png)

Description fields provide information about what a badge represents. The Description fields include: the badge issuer; a short tagline-style description; tags for keywords related to the badge; a description for the badge earner; a description for the badge consumer.

*Notes on description fields*:

* The description for _earners_ focuses on helping people to decide whether or not they want to apply for the badge. 
* The description for _consumers_ focuses on people who may end up viewing a badge when a successful earner displays or shares it.

Next switch to the _Options_ tab.

### Options

![Badge Options Editing](https://cloud.githubusercontent.com/assets/6666370/3228775/f5c40418-f08a-11e3-811d-3d8791c89d4c.png)

In the _Options_ section, you can configure various properties and constraints on your badge. You can set time estimates for the badge, as well as selecting types, categories and standards. You can also optionally apply restrictions on your badge. For example, you may wish to limit how many people can earn the badge or how many times the same person can earn it.

#### Types and Categories

The types and categories you see in the BadgeKit _Options_ section allow issuers to apply additional layers of classification to their badges. These are entirely optional and can be used to reflect your own badge issuing context.

As you will see from the drop-down list, the badge _Type_ is a way to define the type of skill or achievement that the badge represents. Current types include _Community_, _Skill_, _Knowledge_ and _Showcase_. 

The _Category_ list allows you to categorise the area of life or education to which the achievement represented by the badge applies. Current categories include _Exploring Earth and Space_, _Work & Career_, _Community Action_, _Sport & Wellness_, _Design & Making_, _Media & Music_, _Performing Arts_, _Storytelling_, _Coding & Gaming_, _Numbers_ and _Zoology_. 

The types and categories have been defined in consultation with partner organizations and will be developed to suit an increased range of issuers on an ongoing basis.

#### Standards Alignment

Notice that you can specify standards that a badge aligns to. You can add a name, URL and description for each standard:

![Standards Alignment](https://cloud.githubusercontent.com/assets/6666370/3228796/48275f3e-f08b-11e3-9ef1-c487c3eab044.png)

Now let's look at the _Criteria_ tab.

### Criteria

![Badge Criteria Editing](https://cloud.githubusercontent.com/assets/6666370/3228811/84137320-f08b-11e3-99b3-ba43ee7853a3.png)

The _Criteria_ for a badge define the requirements for earning it. The criteria you enter may be viewed by potential applicants and by reviewers assessing applications for the badge. 

You can specify the evidence applicants must submit in order to apply for the badge, choosing an optional type of evidence (which can be URL, Text, Video, Photo or Sound). You can include notes for assessors to help them when they review applications, as well as links to rubric material relevant to the badge's assessment. 

Use the drop-down list to configure the number of criteria items you want to define for a badge and define whether or not each item is required to earn the badge.

Next switch to the _Milestone_ tab.

### Milestone

![Badge Editing Milestone](https://cloud.githubusercontent.com/assets/6666370/3014290/1d80aa88-df56-11e3-92c9-be242474dd97.png)

You can define milestones for badge earners. When an earner successfully acquires a particular set of badges, they can be automatically issued a milestone badge. This allows you to acknowledge higher-level experiences and skills. Conversely, a milestone badge allows you to create smaller, more granular badges that culminate in this badge. 

In BadgeKit, select the _Yes_ radio button to classify a draft as a milestone badge. The editor will then present a field in which you can specify how many badges are required to earn this milestone badge. You can then click the + button to choose existing badges which will count towards this milestone badge.

![Milestone Badge Chooser](https://cloud.githubusercontent.com/assets/6666370/3014311/78772b7e-df56-11e3-84af-89e91d7a1c0a.png)

Select badges using the checkbokes that appear next to them in the list. Closing the pop-up will show the badges you selected within the _Milestone_ section of the editor.

![BadgeKit Milestone Editing](https://cloud.githubusercontent.com/assets/6666370/3014358/fff840c4-df56-11e3-8427-e2c52a64c37b.png)

Last but not least, let's look at designing the _Visual_ aspect of a badge.

### Visual

![Badge Visual Editing](https://cloud.githubusercontent.com/assets/6666370/3014373/3fb02e16-df57-11e3-8380-86027c86ff10.png)

BadgeKit includes the tools to design a new badge from scratch by combining various visual elements - we've made it easy to create an effective, eye-catching badge, so you don't need to be an expert designer! However, if you do have a badge design prepared outside of BadgeKit that you want to use, you can upload it (images should be in PNG format, ideally 90 pixels wide).

Choosing _Upload_ will allow you to select a file from your computer. Choosing the _Design from Scratch_ option will take you to the badge design studio. 

By configuring the shapes, background, text, icon and colors, you can tailor your design to reflect the nature of the badge as well as any existing visual styling approach you are working with. You can work on your design at your own pace, seeing the visual preview update as you make choices from the panel below.

![Badge Design Studio](https://cloud.githubusercontent.com/assets/6666370/2820847/f171f4e0-cefe-11e3-9585-8257f7fdc6fe.png)

The first tab you will see is the _Shape_ tab, via which you can select from a series of typical badge shapes.

Selecting the _Background_ tab will allow you to upload a background image if you plan on using one - this isn't necessary, but some issuers use consistent backgrounds to keep their badges in line with their overall branding look and feel.

![Badge Background](https://cloud.githubusercontent.com/assets/6666370/2820845/f165e182-cefe-11e3-9d98-34165bbe6c72.png)

In the _Graphic_ tab, you can choose from an extensive selection of meaningful icon images to clearly define the nature and purpose of your badge.

![Badge Graphics](https://cloud.githubusercontent.com/assets/6666370/2820844/f161ad1a-cefe-11e3-8477-0b1ee7d2fedf.png)

The _Color_ tab can be a particularly useful tool to create a visually appealing badge design. Here you can choose from a range of carefully selected color sets, safe in the knowledge that the colors will complement one another successfully!

![Badge Colors](https://cloud.githubusercontent.com/assets/6666370/2820843/f1610270-cefe-11e3-8d7d-d1cd9301a8e0.png)

While editing your badge, you can move and resize the graphic to suit. Use the handle at the top to move the graphic around the badge area:

![Badge Graphic Moving](https://cloud.githubusercontent.com/assets/6666370/2820842/f160c152-cefe-11e3-94b6-e4cd4aa77a12.png)

Use the handles you can see around the graphic to scale and resize it:

![Badge Scale](https://cloud.githubusercontent.com/assets/6666370/2820840/f15f7aea-cefe-11e3-9274-fb19ebc4f9c3.png)

Finally, the _Branding_ tab allows organizations (such as cities) to assert consistent branding across a set of badges, using ribbons:

![Badge Branding](https://cloud.githubusercontent.com/assets/6666370/2820841/f15fe50c-cefe-11e3-8e85-c9de5e7c8da2.png)

If you want to start your badge design over again, just click the _Clear Design_ button. To save your design, choose _Save and Exit_. As with all other aspects of your badge, you can return to work on the design anytime until you're ready to publish.

![Badge Design Preview](https://cloud.githubusercontent.com/assets/6666370/3014414/bbedc678-df57-11e3-9666-ce934956e91e.png)

When you navigate back to the directory for badge _Drafts_, you will see a preview of your design in the listing.

![Badge Design Directory](https://cloud.githubusercontent.com/assets/6666370/2820838/f1527246-cefe-11e3-9e11-2c3cbff15cbc.png)

## Applications

Once a badge is published, people will be able to apply for it. You can review badge applications within BadgeKit using the _Applications_ menu.

Badges you publish are made available for listing on your own site via the [BadgeKit API](https://github.com/mozilla/badgekit-api/wiki). You can then allow earners to apply for a badge through your site, forwarding their application data to the API. At this point the application will appear in the BadgeKit app, in the _Applications_ section.

To access any outstanding badge applications, choose _Pending_.

### Pending

![BadgeKit Applications Menu](https://cloud.githubusercontent.com/assets/6666370/2780166/e9d213a4-cb03-11e3-84ec-47c0c3eda779.png)

Assessors can review badge applications in BadgeKit, viewing evidence and rubrics for the badge, as well as the optional notes you can define when you create your badges. The assessor can then submit their badge review in BadgeKit, at which point your own site can receive notification via the API webhooks. You can then communicate with the earner - hopefully offering them a badge following a successful application!

What a BadgeKit user sees in the _Applications_ section depends on their account settings. Users can see applications for whatever systems, issuers or programs they have been granted permissions for. The pending application list displays each badge name, together with a link to its details, and links to any outstanding applications for it.

![Pending Applications](https://cloud.githubusercontent.com/assets/6666370/2820593/f9aab988-cefb-11e3-8615-9171695fc509.png)

### Review

Clicking a user application in the badge list will take you to the review section of BadgeKit. The first page displays the badge description. You can see the user email address at all times while reviewing. BadgeKit will save the review automatically if you leave the page idle.

![Application Description](https://cloud.githubusercontent.com/assets/6666370/2820594/f9ab2602-cefb-11e3-99e9-c23a62f6c9b9.png)

The _Evidence_ tab is key to the application review - here you can see evidence submitted by the potential badge earner in support of their application.

![Badge Application Evidence](https://cloud.githubusercontent.com/assets/6666370/2820592/f9aa69d8-cefb-11e3-9128-4901f86ddff8.png)

The page displays an overview of what the applicant submitted when they applied for the badge, so that you can review whether or not they meet the badge requirements. Issuer sites connected to BadgeKit API will forward earner evidence when someone applies for a badge, with the evidence then visible within the pending application in BadgeKit.

The _Criteria_ tab streamlines the process of reviewing a badge application by listing the badge criteria, each accompanied by a radio button to affirm or deny that the applicant meets the requirement and an indicator of whether or not the criteria is required.

![Badge Application Criteria](https://cloud.githubusercontent.com/assets/6666370/2820591/f9a9ed8c-cefb-11e3-998c-988e688b7f18.png)

You can opt to provide comments on individual criteria. If you mark each required criteria as being met by the applicant, BadgeKit will automatically process the badge application review as a successful one. In such cases you will see a graphic indicator of this via the little tick icon above the editable sections.

The _Finish_ tab in the application review section of BadgeKit allows you to provide detailed feedback to the badge applicant, before submitting your review. You can cancel and exit at any time instead.

![Application Finish](https://cloud.githubusercontent.com/assets/6666370/2820590/f9a9aeb2-cefb-11e3-895b-b6c945a967a8.png)

What happens next depends on how your own site is plugged into BadgeKit. The API notifies issuer sites via the webhook URL when an application is submitted. At this point you will likely want to forward the application review result to the earner, offering them the badge if the application was successful, forwarding feedback either way. As you will notice, when you submit a review, BadgeKit keeps the application in the pending list until the badge is actually awarded - this happens when the earner agrees to accept the badge. 

For example, the following email is sent to successful applicants for badges that are part of the Open Badges project itself:

![Application Email](https://cloud.githubusercontent.com/assets/6666370/2820589/f9a6762a-cefb-11e3-9037-c9a9f87f926b.png)

The earner can then click to accept the badge, at which point the issuer site again communicates with BadgeKit API, this time to award the badge - the application will stop appearing in the pending list when this occurs. The API outputs another message when an issuer site makes the call to actually award the badge, at which point you can again respond to the event by contacting the earner directly. __These API steps are in place so that you remain in control over all earner interaction with your badging system__.

As you can see from the example email, a typical follow-up task is offering to let the earner push their new badge to their backpack - the Open Badges team is currently working on a new federated backpack, so watch this space for developments on that!

## Account Settings

The login/account menu lets you configure your account settings and log out of BadgeKit. If you browse to your _Settings_, you will see that you can manage BadgeKit user accounts.

![Account Settings](https://cloud.githubusercontent.com/assets/6666370/2757519/2bc347f4-c985-11e3-8761-0d1d9c879ce0.png)

To manage user accounts, select a System, Issuer and Program (if you are using these admin levels).

![Account Systems](https://cloud.githubusercontent.com/assets/6666370/2757539/5c8b9cd8-c985-11e3-8f6c-baea603a697c.png)

Select _System Users_, _Issuer Users_ or _Program Users_ to manage accounts and permission levels. You can add user emails to any admin levels they need access to, which will determine what they see when they log into BadgeKit.

You can also configure permissions for each user within their System context - users can draft, publish and review.

![User Permissions](https://cloud.githubusercontent.com/assets/6666370/2793653/958beb6e-cbe2-11e3-9a2f-4cfc80aebd1c.png)

## Account Context

When you are logged into BadgeKit, what you see will depend on your current context. For example, if the same login gives you access to more than one system, issuer or program, you can toggle between them using the control at the top of BadgeKit. 

![System Context](https://cloud.githubusercontent.com/assets/6666370/2987251/30ff8d98-dc4c-11e3-8184-04160e59c95f.png)

This lets you browse badges and applications for particular systems, issuers and programs.

![Context Switching](https://cloud.githubusercontent.com/assets/6666370/2987260/475474be-dc4c-11e3-813c-1c4770a147fb.png)

## Additional Info

Navigate to the _Help_ section in BadgeKit for additional information. Support is available through a variety of channels, just choose the option that suits you best! You may also like to watch our [BadgeKit webinar trainings](http://www.youtube.com/watch?v=uvz-chEpi7Q) for a full walk-through of the tools.