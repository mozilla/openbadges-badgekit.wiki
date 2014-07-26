Welcome to the glossary! Below you will find definitions of terms related to Open Badges and applications, including BadgeKit and the Mozilla Backpack.

The glossary is split into: [nouns/ adjectives](#badges) and [verbs](#badging). Definitions link to each other, so you can explore the meanings of related terms in a logical way.

## BADGES 
*nouns/ adjectives*

<a name="actions"></a>**Actions**

In BadgeKit, you can carry out various actions on badges and templates, you can:
* [review](#review) [applications](#application) for the badge
* [issue](#issue) the badge by email or [claim code](#claim-code)
* view claim codes
* edit the badge
* copy the content of the badge into a new [draft](#draft)
* [archive](#archive) the badge
* delete the badge.
The visible actions are determined by the [state](#state) of the badge or template you are viewing.

<a name="active"></a>**Active**

Active is the name given to one of the [states](#state) a badge can be in in BadgeKit. An active badge is a [published](#publish) badge [available](#available) for earning.
* Other states a badge can be in include [draft](#draft) and [archived](#archived).

<a name="application"></a>**Application**

[Earners](#earner) submit badge applications together with any relevant supporting [evidence](#evidence). [Reviewers](#reviewer) [assess](#assess) badge applications, referring to badge [criteria](#criteria).

<a name="archived"></a>**Archived**

Archived is one of the [states](#state) a badge can be in in BadgeKit. An archived badge is a [badge](#badge) not currently [active](#active) or [available](#available) to earn.

<a name="assertion"></a>**Assertion**

An assertion is a JSON-structured representation of the data for a specific [badge](#badge) that has been [awarded](#award). The assertion for a badge includes various data items required by the Open Badges Specification. 
* Required data items in an assertion include: a unique ID; the recipient; the badge URL; verification data; the issue date. 
* Assertions can optionally also include: the badge image; an evidence URL; an expiry date.
* An assertion can be stored in a hosted file or can comprise a signed JSON representation returned from the issuer API.
* See the current [assertion specification](https://github.com/mozilla/openbadges-specification/blob/master/Assertion/latest.md) for full details.

<a name="available"></a>**Available**

An available badge is one [earners](#earner) can [apply](#apply) for.
* Badge [issuers](#issuer) can use BadgeKit to create badges they want earners to be able to apply for. In BadgeKit, you can design a badge and define the data within it. When you are ready to make the badge available, you can then [publish](#publish) it from a [draft](#draft) in BadgeKit. In order to provide earners with access to available badges, an issuer can implement a badge listing within their own site using the [BadgeKit](#badgekit) API.

<a name="backpack"></a>**Backpack**

A tool used to [collect](#collect), [share](#share) and display earned [badges](#badge). One example is the [Mozilla Backpack](#mozilla-backpack) - a [federated backpack](https://github.com/mozilla/badgekit-backpack/) is also under development.

<a name="backpack-connect"></a>**Backpack Connect**

[Backpack Connect](https://github.com/mozilla/openbadges/wiki/Using-the-Backpack-Connect-API) is an API provided within the [Mozilla Backpack](#mozilla-backpack). With Backpack Connect, badge [issuers](#issuer) can utilize persistent access to the earner's Mozilla Backpack, pushing awarded badges to it without having to request the earner's permission each time. Issuer access can be managed by the [earner](#earner) within their Mozilla Backpack account.

<a name="badge"></a>**Badge**

A digital representation of a skill, learning achievement or experience. Badges can represent competencies and involvements recognized in online or offline life. Each badge is associated with an image and some [metadata](#metadata). The metadata provides information about what the badge represents and the evidence used to support it.
* [Earners](#earner) can display their badges online and can [share](#share) badge information through social networks.
* In BadgeKit, badge [issuers](#issuer) can create badges, then use the BadgeKit API to present them within their own sites - earners can then choose to apply for the badges.
* A badge awarded to a specific earner is a badge instance.

<a name="badge-class"></a>**Badge Class**

A badge class is a definition of an earnable badge, which may potentially be awarded to one or more earners. Badge [issuers](#issuer) define each badge class using a JSON file in which the fields describe what the badge represents. A badge class includes a link to the [issuer organization JSON](#issuer-organization) for the badge. Each time a badge is awarded to an earner, the badge issuer creates a badge [assertion](#assertion) which includes a link to the badge class.

<a name="badgekit"></a>**BadgeKit**

BadgeKit is a set of tools to make it easier for organizations to work with Open Badges. BadgeKit includes two main components:
* A Web application to handle various parts of the badge [issuing](#issue) process, including:
 * Creating badges - defining their visual appearance and metadata
 * Controlling badge [state](#state) - [drafting](#draft), [publishing](#publish) and [archiving](#archive) badges
 * Providing access to badge [applications](#application) - letting [reviewers](#reviewer) [assess](#assess) applications and make issuing decisions
 * Administering user accounts for badge creators, reviewers, assessors and other participants.
* An API issuers can use when providing interaction with badge [earners](#earner)
 * Issuer sites can use the APIs to provide a front-end interface for badge earners, with BadgeKit providing the back-end processing.
 * The BadgeKit API lets issuer sites respond to events/ state changes that take place in BadgeKit, so that the issuer can customize the experience their badge earning community has, as well as handling the data for their own badge earners.

BadgeKit can be used in two ways:
* The private beta hosted service at [BadgeKit.org](http://badgekit.org) (sign-up has now ended).
* You can host BadgeKit on your own server - the code is all on [GitHub](https://github.com/mozilla/openbadges-badgekit).

<a name="claim-code"></a>**Claim code**

A code created by an [issuer](#issuer) and given to an [earner](#earner) when they earn a badge. The earner can take the code and [claim](#claim) the badge associated with that code. 
* Claim codes can be [unique](#unique) to the [earner](#earner) or [multi-use](#multi-use) so that many different earners can use a code to claim the same badge.

<a name="consumer"></a>**Consumer**

The consumer is someone viewing a badge [awarded](#award) to an [earner](#earner)
* Examples could include colleagues, peers and potential employers.

<a name="criteria"></a>**Criteria**

A definition of the requirements for earning a [badge](#badge)
* A badge may be associated with multiple criteria
* Criteria can be required or not
* Criteria must be associated with a description and indication of acceptable [evidence](#evidence).

<a name="description"></a>**Description**

Badges are accompanied by descriptions when they are listed, shared and displayed.
* Each [badge](#badge) can include a short tag-line, a description for [earners](#earner) and one for [consumers](#consumer).

<a name="directory"></a>**Directory**

An interactive listing of badges
* The BadgeKit application presents a badge directory when users log in.
* Includes [templates](#template), [drafts](#draft), [published](#publish) and [archived](#archived).

<a name="displayer"></a>**Displayer**

A badge displayer accesses badges that are publicly available and displays them in an online context. The process involves [verification](#verify).

<a name="displayer-api"></a>**Displayer API**

The [Displayer API](https://github.com/mozilla/openbadges/wiki/Using-the-Displayer-API) is a tool provided within the [Mozilla Backpack](#mozilla-backpack). Badge [displayers](#displayer) can use the API to retrieve badges associated with an earner's email address. Displayers can only retrieve badges the earner has designated as public.

<a name="draft"></a>**Draft**

Draft is one of the [states](#state) a badge can be in in BadgeKit. A draft badge is a saved [badge](#badge) that's not yet [active](#active).

<a name="earner"></a>**Earner**

A person who has met the necessary requirements to earn a [badge](#badge).
* Earners apply for badges through issuer sites, their applications can then be reviewed in BadgeKit. 

<a name="evidence"></a>**Evidence**

Submitted proof that an [earner](#earner) meets the [criteria](#criteria) for a badge they are [applying](#applying) for
* Can be links, text, images, and other media.

<a name="feedback"></a>**Feedback**

When an [assessor](#reviewer) decides whether or not an applicant has met the [criteria](#criteria) for a badge, they can forward feedback regarding the decision
* Depending on whether the [earner](#earner) is under 13 or not, the feedback will be a set of pre-canned messages or come free-form. 

<a name="group"></a>**Group**

An [optional](#options) set of related [badges](#badge)
* See also [program](#program).

<a name="issuer"></a>**Issuer**

Person or organization who creates/ offers badges and [issues](#issue) them to [earners](#earner)
* An issuer belongs to a single [system](#system).
* An issuer can have multiple [programs](#program), with each program having multiple badges.
* An issuer can use BadgeKit to create badges. The issuer will typically have their own website for interacting with badge earners. This website can communicate with BadgeKit through the API. The issuer site can list available badges and let earners [apply](#apply) for them. Those badge [applications](#application) can then be accessed and [reviewed](#review) in BadgeKit. When a badge is [issued](#issue) in BadgeKit, the issuer website can detect this and respond, communicating with the earner.
* An example issuer could be "Chicago Public Library", within the system "Chicago Summer of Learning" and with multiple programs including "Rahm's Readers".

<a name="issuer-api"></a>**Issuer API**

The [Issuer API](https://github.com/mozilla/openbadges/wiki/Using-the-Issuer-API) is a resource provided within the [Mozilla Backpack](#mozilla-backpack). With the Issuer API, badge [issuers](#issuer) can push the badges they [award](#award) earners to the earner's Mozilla Backpack. The [earner](#earner) can then manage visibility of the badge, optionally making it available for public display.

<a name="issuer-organization"></a>**Issuer Organization**

When an [issuer](#issuer) creates badge classes, they include a link to another JSON file including information about the issuer organization. The information includes the issuer web address, which is used to [verify](#verify) the badge award.

<a name="limit"></a>**Limit**

[Optional](#options) maximum number of times a badge can be [awarded](#award).

<a name="metadata"></a>**Metadata**

Information contained within a [badge](#badge) that defines it
* Includes name, [description](#description), and links to other important details like the badge's [criteria](#criteria), [evidence](#evidence) and [issuer](#issuer) information.
* You can define the metadata when you create a badge in [BadgeKit](#badgekit).

<a name="milestone"></a>**Milestone**

When someone earns a specific set of [badges](#badge), they can be [awarded](#award) a milestone badge representing this collective achievement.
* This allows [issuer](#issuer) to acknowledge higher-level experiences and skills. Conversely, a milestone badge allows issuer to create smaller, more granular badges that culminate in this badge.
* BadgeKit will allow issuers to manage milestone badges.

<a name="mozilla-backpack"></a>**Mozilla Backpack**

The [Mozilla Backpack](https://github.com/mozilla/openbadges) is a tool for earners to collect, share and display the badges they have been awarded. [Earners](#earner) can import badges into the Mozilla Backpack and [issuers](#issuer) can offer to push the badges they award to the Backpack. Once a badge is in the earner's Mozilla Backpack, they can organize it into groups and control visibility. Public badges are discoverable by badge [displayers](#displayer).

<a name="multi-use"></a>**Multi-use**

[Claim code](#claim-code) that can [optionally](#options) be used to [issue](#issue) a badge to multiple [earners](#earner).

<a name="options"></a>**Options**

Each badge has a set of options regarding [issue limits](#limit), [claim codes](#claim-code), [time limits](#time) and [uniqueness](#unique).

<a name="pending"></a>**Pending**

When an [earner](#earner) applies for a badge, this creates a pending [application](#application) in BadgeKit. [Reviewers](#reviewer) can view and [assess](#assess) pending applications in BadgeKit, submitting assessment decisions.

<a name="program"></a>**Program**

Badge [issuers](#issuer) can choose to organize [groups](#group) of badges into programs. A program can include multiple badges grouped in a logical way.
* A program always belongs to a single [issuer](#issuer).
* An issuer can have multiple programs. 
* A program can include multiple [badges](#badge).
* An example of a program could be "Rahm's Readers" (through the issuer "Chicago Public Library").

<a name="published"></a>**Published**

Published is one of the [states](#state) a badge can be in in BadgeKit. A published badge is an [active](#active) badge available for [earning](#earn).
* In BadgeKit you can carry out several [actions](#actions) on a published badge.

<a name="reviewer"></a>**Reviewer (also Assessor, Mentor)**

Person or software responsible for checking [evidence](#evidence) to see if it meets badge [criteria](#criteria) 
* May involve a [rubric](#rubric) 
* Can be Expert/ Peer/ Self/ Algorithmic
* Reviewers can manage badge [applications](#application) in BadgeKit.

<a name="rubric"></a>**Rubric**

A tool used to [assess](#assess) badge [criteria](#criteria) in a standardized way
* Aids consistency in review
* Can also be used to check [evidence](#evidence) to see if it meets badge criteria (if the badge requires evidence).

<a name="state"></a>**State**

In BadgeKit, a badge is typically modelled as being in one of these states:
* [Draft](#draft)
* [Active](#active)/ [Published](#published)
* [Archived](#archived)

<a name="system"></a>**System**

A collection of issuers, programs and badges connected by a plan/ goal/ idea
* A system can have multiple [issuers](#issuer), with each issuer potentially issuing badges under multiple [programs](#program).
* A server running BadgeKit could cater to one or more systems.
* An example system could be a city running an education project in which various institutions act as issuers, e.g. "Chicago Summer of Learning" which could include multiple issuers such as "Chicago Public Libary", which could have multiple programs including "Rahm's Readers".
* BadgeKit users are given permissions for particular systems - users with access to more than one system can toggle between system contexts using the control at the top of the page whenever logged in.

<a name="tags"></a>**Tags**

When a badge is created, you can add relevant tags to its [description](#description) data
* For the [earner](#earner), badge tags can aid the process of finding badges to [apply](#apply) for.

<a name="template"></a>**Template**

A generic [badge](#badge) used to initiate a new [draft](#draft) badge - you can create, edit and use templates in the BadgeKit application:
* A template can be thought of as the blueprint, cookie-cutter or stencil for a new draft badge, you can use any of the elements within it and can edit it however necessary.
* Templates make it easier to remix badge elements and to work on badges collaboratively.
* Templates can include all and only the fields you want to re-use, unlike a finished badge in which the data must be complete.
* A template, like a draft, can be saved in any state of completion.
* When you use a template, BadgeKit creates a new draft badge.
* You can share templates between systems, by copying the share URL in the Action section for a template, then copying it into the templates directory for another system.

<a name="time"></a>**Time**

A [badge](#badge) can be associated with an [optional](#options) time constraint for earning it.

<a name="unique"></a>**Unique**

A [claim code](#claim-code) can [optionally](#options) be unique to a single [earner](#earner).

## BADGING 
*verbs*

<a name="apply"></a>**Apply**

[Earner](#earner) submits [evidence](#evidence) to demonstrate that they have earned a [badge](#badge).

<a name="approve"></a>**Approve**

[Earner](#earner) is [assessed](#assess) as having met the badge [criteria](#criteria).

<a name="archive"></a>**Archive**

Make a currently [active](#active) badge no longer active
* [Archived](#archived) badges cannot be earned while they are [inactive](#inactive).
* In BadgeKit, you can access data related to archived badges and can copy their content into new badges.

<a name="assess"></a>**Assess** 

[Review](#review) [evidence](#evidence) (when evidence is required) to decide whether an [earner](#earner) has met the [criteria](#criteria) for a badge
* Assessment can sometimes involve a [rubric](#rubric), defined within the badge [metadata](#metadata)
* Reviewers can access badge applications to assess in the BadgeKit application.

<a name="award"></a>**Award**

Non-technical term for [issuing](#issue)
* Alternatives include Present, Confer, Grant.

<a name"bake"></a>**Bake**

Badge baking is the process of embedding [assertion](#assertion) data into a badge image. The Mozilla Backpack includes a tool for [baking](https://github.com/mozilla/openbadges/wiki/Badge-Baking) badges.

<a name="claim"></a>**Claim**

[Earner](#earner) carries out necessary steps to connect an earned [badge](#badge) to their identity.
* Follows receipt of [claim code](#claim-code).

<a name="collect"></a>**Collect**

[Earners](#earner) can collect [awarded](#award) badges and display them in [backpacks](#backpack).

<a name="design"></a>**Design**

When an [issuer](#issuer) creates a new badge, they can configure the data associated with it and its [visual](#visuals) appearance.
* Issuer personnel can configure badge designs within the BadgeKit application or can upload designs prepared elsewhere.

<a name="earn"></a>**Earn**

An [earner](#earner) meets the [criteria](#criteria) to be awarded with a badge, sometimes by submitting [evidence](#evidence).

<a name="inactive"></a>**Inactive**

When a badge is [archived](#archive) it becomes inactive, and can no longer be earned - see also [state](#state).

<a name="issue"></a>**Issue**

Connect a badge to a person - this happens when an [earner](#earner) makes a successful badge [application](#application). Badges can also be issued by submitting claim codes, or directly by the issuer to the earner email address. Issuing a badge means creating a badge instance for the earner email address.
* Non-technical term: [award](#award)
* Note that in BadgeKit, issuing a badge simply means creating a badge instance for a particular earner email in the data store. BadgeKit will not actually contact the earner at any stage - this is left to issuers to remain in control over interaction with their own communities.

To create a badge instance, the issuer creates an [assertion](#assertion) file, which includes JSON indicating information about the badge award.

<a name="publish"></a>**Publish**

Make a [draft](#draft) badge [active](#active) - this can be done in BadgeKit.
* Once a badge is active, [earners](#earner) can [apply](#apply) for it
* Some attributes may not be editable when a badge is in published [state](#state).

<a name="re-apply"></a>**Re-apply**

[Earners](#earner) can re-apply for badges if an initial [application](#application) is unsuccessful based on the badge [criteria](#criteria).

<a name="review"></a>**Review**

[Assessor](#reviewer) considers whether the [evidence](#evidence) in the badge [application](#application) meets the [criteria](#criteria) for the badge
* Sometimes based on a [rubric](#rubric).
* Reviewers can view badge applications in BadgeKit.

<a name="revoke"></a>**Revoke**

A badge issuer can decide to revoke a badge they issued. Badge [displayers](#displayers) are required not to display badges that have been revoked.

<a name="share"></a>**Share**

* [Earners](#earner) can share [awarded](#award) badges through social media.
* [Issuers](#issuer) can share [draft](#draft) badges for input from colleagues or other parties.

<a name="verify"></a>**Verify**

Confirmation that a specific badge was [awarded](#award) by the [issuer](#issuer) to a specific person. Badge [displayers](#displayer) are responsible for verifying issued badges using badge [assertion](#assertion) data.

<a name="visuals"></a>**Visuals**

In BadgeKit, [issuers](#issuer) can determine the visuals for a [badge](#badge) by uploading an existing image or [designing](#design) the badge using a set of standard controls.
