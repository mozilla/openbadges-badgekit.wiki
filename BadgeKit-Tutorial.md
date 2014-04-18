BadgeKit supports various parts of the badging process, from creating badges to assessing applications for them and ultimately issuing them. Badge creation is made easy using templates and drafts, so you can work on badges at your own pace and involve colleagues in the process. Assessors can review badge applications and make awarding decisions by referring to badge criteria or rubrics.

This tutorial is aimed at helping people to use the hosted private beta BadgeKit site - sign up to request access at [BadgeKit.org](http://badgekit.org). If you're a developer and want to work with the BadgeKit API, have a look at the [BadgeKit API Introduction](https://github.com/mozilla/openbadges-badgekit/wiki/BadgeKit-API-Introduction), [Self-Hosting Guide](https://github.com/mozilla/openbadges-badgekit/wiki/BadgeKit-Self-Hosting-Guide), [Using BadgeKit API](https://github.com/mozilla/badgekit-api/wiki/Using-BadgeKit-API) tutorial and [Troubleshooting Guide](https://github.com/mozilla/openbadges-badgekit/wiki/Troubleshooting-BadgeKit). The [BadgeKit Glossary](https://github.com/mozilla/openbadges-badgekit/wiki/Glossary) provides clear definitions of any badging terms you are unsure of. For answers to some Frequently Asked Questions about BadgeKit, visit the [BadgeKit Help section](https://badgekit.org/help).

## Login

Login to BadgeKit to begin. When you click Log In you will be prompted to sign in using Mozilla Persona - if you do not have a [Persona](http://www.mozilla.org/en-US/persona/) account, create one now.

![BadgeKit Directory Templates](https://f.cloud.github.com/assets/6666370/2335204/96f63f78-a481-11e3-8203-717d68c88dbe.png)

Once logged in you will see your BadgeKit directory. Here you can access your badges, including drafts and templates. Initially you will see some sample templates.

Using the menu items, you can manage badges and applications, access help information and administer your account settings.

![BadgeKit Badges Menu](https://f.cloud.github.com/assets/6666370/2326384/5c97a492-a3e2-11e3-86cf-6d1788865b57.png)

## Badges

The Badges menu provides quick links to badge templates and drafts, published badges and archived badges. You can start creating a new draft badge or template straight away. Notice that in each part of the directory, you can sort your badges in various ways to help find what you are looking for.

As you will see throughout this tutorial, BadgeKit models both badge templates and draft badges. We will explore more about these concepts as we go along. The following diagram provides a handy overview of the badging lifecycle - you may wish to refer to this when you start using BadgeKit.

![Badge Lifecycle](https://f.cloud.github.com/assets/53411/2347701/9988a7fc-a54f-11e3-9d73-d6f0a2d1962e.png)

Navigate to your badge _Templates_. 

### Templates

<img src="https://f.cloud.github.com/assets/53411/2347702/998b4f8e-a54f-11e3-9da8-4fcda45a6d39.png" alt="Templates" width="200px"/>

Templates are among the key features in BadgeKit - check out [Templates make Open Badges even more open](http://notebook.ideapublic.org/2014/03/badge-templates/) for an exploration of what templates can bring to badging!

Templates allow you to remix badges, re-using badge elements and speeding up the badge creation process. You can also use templates to work on badges collaboratively. A good way to get started using BadgeKit is to browse some of the templates you see listed. Click _View_ to see the details for a template and _Edit_ to reconfigure these details yourself. When you begin creating your own badges, the templates can provide a helpful starting point. Think of a template as a badge stencil or cookie-cutter - you use it to create a badge.

For example, you might create a template based on the type of skill the badge represents, such as soft-skills or achievements. Or you might create a template for a particular subject, such as art or science. With a template you only need to use those fields you plan on re-using, unlike a finished badge in which your data needs to be complete.

![BadgeKit Directory Sort](https://f.cloud.github.com/assets/6666370/2335194/87ac1d76-a481-11e3-99f9-538b85e33d5f.png)

When you approach the task of creating a new badge, you can either base it on an existing template or create a new template by clicking _Start_. You will then be able to use the template ingredients in future badges. View and edit some of the templates you see now.

To create a new draft badge based on an existing template, click _Use_. You can then edit the details and save your new draft. 

Later we will look at badge editing in more detail.

Now let's look at draft badges - use the _Badges_ menu to browse yours now.

### Drafts

<img src="https://f.cloud.github.com/assets/53411/2347703/998b8756-a54f-11e3-8637-7b212f79b0b7.png" alt="Drafts" width="200px"/>

Creating a new badge can take time and, as with templates, you may want to involve your colleagues in the process. Draft badges allow you to work on badges at a pace that suits you, adding and editing elements as you go along. You can share a draft badge for input from other people and don't need to publish it until you're completely happy with it.

![BadgeKit Directory Drafts](https://f.cloud.github.com/assets/6666370/2335209/a48acffa-a481-11e3-8ffe-5ea123b39121.png)

The following diagram represents the badge creation process in BadgeKit, from template, to draft and finally published badge:

![The Birth of a Badge](https://f.cloud.github.com/assets/53411/2347706/998d3998-a54f-11e3-92b8-84cab2776e1c.png)

You will see some initial draft badges in the Drafts section in BadgeKit. Here you can _View_ and _Edit_ draft badges, or create a new draft by clicking _Start_.

Now browse to _Published_ badges using the menu.

### Published

<img src="https://f.cloud.github.com/assets/53411/2347704/998cd3a4-a54f-11e3-8d16-ce0e2573542b.png" alt="Published" width="200px"/>

Once you have a set of published badges, you can use BadgeKit to manage them. Use the links to _Edit_ or _View_ a published badge. 

![BadgeKit Published Badges](https://f.cloud.github.com/assets/6666370/2335215/b0f6313a-a481-11e3-8d75-5904c70e2061.png)

As you can see, you can also carry out several _Actions_ on a published badge. 

![Published Badge Actions](https://f.cloud.github.com/assets/6666370/2486986/62e7cee0-b12e-11e3-831e-fcdd07c4b3bd.png)

You can share a badge, review any current applications for it, issue it, manage claim codes for it, copy it or archive it.

The share option will provide you with linking or embedding code for the badge. Copying a badge will start a new draft initially populated with the content of the current badge. You can archive a badge if you no longer want it to be issued.

Navigate to your _Archived_ badges.

### Archive

<img src="https://f.cloud.github.com/assets/53411/2347705/998ce858-a54f-11e3-8fe6-cb49c110369d.png" alt="Archived" width="200px"/>

As time passes, you may wish to archive badges. When you archive a badge, this stops it being issued to future applicants and also removes it from default display by the API. However, previous earners of the badge can continue to display and share it. 

![Archived Badges](https://f.cloud.github.com/assets/6666370/2486988/62ecef74-b12e-11e3-8825-c016fb540ce7.png)

When you archive a published badge, you can continue to access the data associated with it using BadgeKit. You can also copy the content of an archived badge into a new draft.

Notice the _Create New_ option in the Badges menu - you can also use this to create a new badge at any time.

### Create New

Whether you create a new draft badge, edit a draft badge or work on a template, you will see the same broad categories in which you define your badge elements. Let's look at these sections in more detail now.

You may find it easiest to start by editing an existing template, as some of the fields will already be filled in.

## Editing Badges

![Editing in BadgeKit](https://f.cloud.github.com/assets/6666370/2326386/5cabd11a-a3e2-11e3-89a0-c20853303737.png)

You can give a name to each draft badge or template you work on. BadgeKit will save your edits as you work. Once you are happy with the content of a draft badge, you can _Publish_ straight from the editing area.

A badge includes several ingredients. As you can see, BadgeKit divides the parts of any badge you are working on into a few broad sections: _Description_; _Options_; _Criteria_; _Milestone_; _Visual_. You can access each of these using the tabs you see while editing.

If you need any additional guidance on any of the badge creation fields, refer to the information displayed and linked to throughout the editing area.

Let's look at each of these in turn, starting with the badge _Description_.

### Description

![Badge Description Editing](https://f.cloud.github.com/assets/6666370/2335226/c72b011a-a481-11e3-98ea-9585b3336864.png)

Description fields provide information about what a badge represents. The Description fields include: the badge issuer; a short tagline-style description; any relevant tags; a description for the badge earner; a description for the badge consumer.

*Notes on description fields*:

* The description for _earners_ focuses on helping people to decide whether or not they want to apply for the badge. 
* The description for _consumers_ focuses on people who may end up viewing a badge when a successful earner displays or shares it.

Next switch to the _Options_ tab.

### Options

![Badge Options Editing](https://f.cloud.github.com/assets/6666370/2326388/5cac6a12-a3e2-11e3-9ae2-c41a1503df70.png)

In the _Options_ section, you can configure various properties and constraints on your badge. You can group badges, set time estimates and expiry dates from which a badge can no longer be considered valid. You can specify licences and claim codes for a badge - your claim codes can be either single-use or multi-use. You can also optionally apply restrictions on your badge. For example, you may wish to limit how many people can earn the badge or how many times the same person can earn it.

Now let's look at the _Criteria_ tab.

### Criteria

![Badge Criteria Editing](https://f.cloud.github.com/assets/6666370/2335231/d138af22-a481-11e3-8a8d-fe151a2f3a12.png)

The _Criteria_ for a badge define the requirements for earning it. The criteria you enter may be viewed by potential applicants and by reviewers assessing applications for the badge. 

You can specify the type of evidence applicants must submit in order to apply for the badge. You can include notes for assessors to help them when they review applications. You can also include links to align with educational standards related to the badge, as well as links to rubric material relevant to the badge's assessment. 

Use the drop-down list to configure the number of criteria items you want to define for a badge.

Next switch to the _Milestone_ tab.

### Milestone

![Badge Milestones](https://f.cloud.github.com/assets/6666370/2326391/5cad5e90-a3e2-11e3-9ea0-c6cceed2101f.png)

You can define milestones for badge earners. When an earner successfully acquires a particular set of badges, they can be automatically issued a milestone badge. This allows you to acknowledge higher-level experiences and skills. Conversely, a milestone badge allows you to create smaller, more granular badges that culminate in this badge. 

Last but not least, let's look at designing the _Visual_ aspect of a badge.

### Visual

![Badge Visual Editing](https://f.cloud.github.com/assets/6666370/2486987/62ecbe8c-b12e-11e3-805b-08aca23b8502.png)

BadgeKit includes the tools to design a new badge from scratch by combining various visual elements. You can alternatively upload a design image you prepared outside of BadgeKit, which should be in PNG format, ideally 90 pixels wide. 

Choosing the _Design from Scratch_ option will take you to the badge design studio. By configuring the shapes, background, text, icon and colors, you can tailor your design to reflect the nature of the badge as well as any existing visual styling approach you are working with.

## Applications

Once a badge is published, people will be able to apply for it. You can review badge applications within BadgeKit using the _Applications_ menu.

To access any outstanding badge applications, choose _Pending_.

### Pending

![BadgeKit Applications Menu](https://f.cloud.github.com/assets/6666370/2326393/5cc0f306-a3e2-11e3-9c90-65a5f400482b.png)

You can manage pending badge applications within BadgeKit, sorting applications by badge, earner, or application date.

To view badge applications already awarded, choose _Awarded_.

### Awarded

The awarded badges list allows you to access historical information about badges already awarded to earners. You can sort the awarded badges by badge, earner or date.

## Account Settings

The login/account menu lets you configure your account settings and log out of BadgeKit. If you browse to your _Settings_, you will see that you can set your profile information, notification settings, privacy options and permissions.

In the _Profile_ section, you can configure your personal settings, including name, email, SMS and language options:

![Account Settings](https://f.cloud.github.com/assets/6666370/2359330/55507cbe-a616-11e3-83d5-7b2e8b983700.png)

In the _Notification_ settings, you can set how you would like to receive account information:

![Notification Settings](https://f.cloud.github.com/assets/6666370/2359332/55a938e0-a616-11e3-9b9f-a702dc1713b3.png)

Your _Privacy_ settings let you choose who can contact you as well as who can access your BadgeKit data:

![Privacy Settings](https://f.cloud.github.com/assets/6666370/2359331/55638f52-a616-11e3-84f6-ea963ab5a6e0.png)

The _Permissions_ section is key to enable collaboration in your BadgeKit projects. Use these settings to invite people to take part in shared programs and configure their access details:

![Permissions Settings](https://f.cloud.github.com/assets/6666370/2359333/55a954a6-a616-11e3-87d8-eb0574a0d1f3.png)

## Help

Navigate to the _Help_ section in BadgeKit for additional information. Support is available through a variety of channels, just choose the option that suits you best!

* Post general questions in our [Community Google Groups](http://bit.ly/OBIGeneral) and post specific technical questions in our [Dev Google Group](http://bit.ly/OBIDev). 
* Reach members of the Open Badges team directly on IRC in the #badges room. 
* Join our [BadgeKit webinar trainings](http://openbadges.tumblr.com/post/78863911882/badgekit-training-webinars) for a full walk-through of the tools.
* Email questions directly to badges@mozillafoundation.org and a member of the team will follow-up.
* Follow or tweet the Open Badges team [@OpenBadges](https://twitter.com/OpenBadges).
