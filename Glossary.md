Welcome to the BadgeKit glossary! Below you will find definitions of terms related to badge issuing with the BadgeKit application.

Definitions link to each other, so you can explore the meanings of related terms in a logical way.

<a name="actions"></a>**Actions**

In BadgeKit, you can carry out various actions on drafts, published badges and templates, you can:
* [issue](#issue) the badge by email
* edit the badge
* copy the content of the badge into a new [draft](#draft)
* [archive](#archive) the badge
* share the badge
* publish the badge
* delete the badge.
The visible actions are determined by the [state](#state) of the badge or template you are viewing.

<a name="active"></a>**Active**

Active is the name given to one of the [states](#state) a badge can be in in BadgeKit. An active badge is a [published](#publish) badge [available](#available) for earning.
* Other states a badge can be in include [draft](#draft) and [archived](#archive).

<a name="application"></a>**Application**

[Earners](#earner) submit badge applications together with any relevant supporting [evidence](#evidence) to demonstrate that they are entitled to the badge. [Reviewers](#reviewer) [assess](#assessment) badge applications, referring to badge [criteria](#criteria). An earner will be awarded the badge if the assessor decides that they meet the criteria.

<a name="archive"></a>**Archive**, **Archived**

Archived is one of the [states](#state) a badge can be in in BadgeKit. An archived badge is a [badge](#badge) not currently [active](#active) or [available](#available) to earn. 

* Archived badges cannot be earned while they are [inactive](#inactive).
* In BadgeKit, you can access data related to archived badges and can copy their content into new badges.

<a name="assertion"></a>**Assertion**

An assertion is a JSON-structured representation of the data for a specific [badge](#badge) that has been [awarded](#award). An assertion represents a single badge awarded to a single earner - it includes information about:

* who earned the badge
* what the badge represents
* who issued the badge

The assertion for a badge includes various data items required by the Open Badges Specification. 
* Required data items in an assertion include: 
 * a unique ID
 * the recipient
 * the badge URL
 * verification data
 * the issue date. 
* Assertions can optionally also include: 
 * the badge image
 * an evidence URL
 * an expiry date.
* See the current [assertion specification](https://github.com/mozilla/openbadges-specification/blob/master/Assertion/latest.md) for full details.

<a name="assessment"></a>**Assessment**, **Assess**

Assessment refers to a badging system in which earners can [apply](#application) for available badges, submitting supporting evidence. To assess a badge, a reviewer will:

* [Review](#review) [evidence](#evidence) (when evidence is required) to decide whether an [earner](#earner) has met the [criteria](#criteria) for a badge
* Assessment can sometimes involve a [rubric](#rubric), defined within the badge [metadata](#metadata)
* Reviewers can access badge applications to assess in the BadgeKit application.
* System admins can determine which applications a particular user has access to in the BadgeKit account settings.

<a name="available"></a>**Available**

An available badge is one people can potentially [earn](#earn).
* Badge [issuers](#issuer) can use BadgeKit to create badges they want earners to be able to apply for. In BadgeKit, you can design a badge and define the data within it. When you are ready to make the badge available, you can then [publish](#publish) it from a [draft](#draft) in BadgeKit. In order to provide earners with access to available badges, an issuer can implement a badge listing within their own site using the [BadgeKit](#badgekit) API.
* If an issuer decides a badge should no longer be awarded, they can [archive](#archive) it.

<a name="award"></a>**Award**

Non-technical term for [issuing](#issue)
* Alternatives include present, confer, grant.

<a name="badge"></a>**Badge**

A digital representation of a skill, learning achievement or experience. Badges can represent competencies and involvements recognized in online or offline life. Each badge is associated with an image and some [metadata](#metadata). The metadata provides information about what the badge represents and the evidence used to support it.
* [Earners](#earner) can display their badges online and can share badge information through social networks.
* In BadgeKit, badge [issuers](#issuer) can create badges, then use the BadgeKit API to present them within their own sites - earners can then choose to apply for the badges.
* A badge awarded to a specific earner is a badge instance, which is represented as an [assertion](#assertion).

<a name="badge-class"></a>**Badge Class**

A badge class is a definition of an earnable badge, which may potentially be awarded to one or more earners. When a badge [issuer](#issuer) creates and issues a badge in BadgeKit, the badge class is created automatically. The badge awarded to the earner is represented as an [assertion](#assertion), which links to the badge class. The badge class in turn includes a link to the [issuer organization JSON](#issuer-organization) for the badge. This makes the data for an awarded badge include information about the earner, the badge itself and whoever issued it.

<a name="badgekit"></a>**BadgeKit**

BadgeKit is a set of tools to make it easier for organizations to work with Open Badges. BadgeKit includes two main components:
* A Web application to handle various parts of the badge [issuing](#issue) process, including:
 * Creating badges - defining their visual appearance and metadata
 * Controlling badge [state](#state) - [drafting](#draft), [publishing](#publish) and [archiving](#archive) badges
 * Providing access to badge [applications](#application) - letting [reviewers](#reviewer) [assess](#assessment) applications and make issuing decisions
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

<a name="claim"></a>**Claim**

[Earner](#earner) carries out necessary steps to connect an earned [badge](#badge) to their identity.
* This would typically involve entering the code into a form, for example on the issuer website.
* Follows receipt of [claim code](#claim-code).

<a name="consumer"></a>**Consumer**

The consumer is someone viewing a badge [awarded](#award) to an [earner](#earner)
* Examples could include colleagues, peers and potential employers.
* Consumers can access the information about a badge which is included in the badge [assertion](#assertion).

<a name="criteria"></a>**Criteria**

A definition of the requirements for earning a [badge](#badge)
* A badge may be associated with multiple criteria
* Criteria can be required or not
* Criteria must be associated with a description and indication of acceptable [evidence](#evidence).

<a name="description"></a>**Description**

Badges are accompanied by descriptions when they are listed, shared and displayed.
* Each [badge](#badge) can include a short tag-line, a description for [earners](#earner) and one for [consumers](#consumer).

<a name="design"></a>**Design**

When an [issuer](#issuer) creates a new badge, they can configure the data associated with it and its [visual](#visuals) appearance.
* Issuer personnel can configure badge designs within the BadgeKit application or can upload designs prepared elsewhere.

<a name="draft"></a>**Draft**

Draft is one of the [states](#state) a badge can be in in BadgeKit. A draft badge is a saved [badge](#badge) that's not yet [active](#active).

<a name="earn"></a>**Earn**

An [earner](#earner) meets the [criteria](#criteria) to be awarded with a badge, sometimes by submitting [evidence](#evidence).

<a name="earner"></a>**Earner**

A person who has met the necessary requirements to earn a [badge](#badge).
* Earners apply for badges through issuer sites, their applications can then be reviewed in BadgeKit. 

<a name="evidence"></a>**Evidence**

Submitted proof that an [earner](#earner) meets the [criteria](#criteria) for a badge they are [applying](#application) for
* Can be links, text, images, and other media.

<a name="feedback"></a>**Feedback**

When an [assessor](#reviewer) decides whether or not an applicant has met the [criteria](#criteria) for a badge, they can forward feedback regarding the decision
* Depending on whether the [earner](#earner) is under 13 or not, the feedback will be a set of pre-canned messages or come free-form. 

<a name="inactive"></a>**Inactive**

When a badge is [archived](#archive) it becomes inactive, and can no longer be earned - see also [state](#state).

<a name="issue"></a>**Issue**

Connect a badge to a person - this is the technical part of awarding a badge to an earner. This may happen when an [earner](#earner) makes a successful badge [application](#application). Badges can also be issued by submitting claim codes, or directly by the issuer to the earner email address. 

Issuing a badge means creating a badge instance (which is represented by an [assertion](#assertion)) for the earner email address.
* Non-technical term: [award](#award)
* Note that in BadgeKit, issuing a badge simply means creating a badge instance for a particular earner email in the data store. ___BadgeKit will not actually contact the earner at any stage - this is left to issuers so that they remain in control over interaction with their own communities.___ The BadgeKit API sends data to the issuer webhook when a badge is issued - including a link to the badge [assertion](#assertion).

<a name="issuer"></a>**Issuer**

In Open Badges, an issuer is a person or organization who creates badges and [issues](#issue) them to [earners](#earner). In BadgeKit, "issuer" is also one of the three admin levels:
* An issuer belongs to a single [system](#system).
* An issuer can have multiple [programs](#program), with each program having multiple badges.

An issuer can use BadgeKit to create badges. The issuer will typically have their own website for interacting with badge earners. This website can communicate with BadgeKit through the API. The issuer site can list available badges and let earners apply for them. Those badge [applications](#application) can then be accessed and [reviewed](#review) in BadgeKit. When a badge is [issued](#issue) in BadgeKit, the issuer website can detect this and respond, communicating with the earner.
* An example issuer could be "Chicago Public Library", within the system "Chicago Summer of Learning" and with multiple programs including "Rahm's Readers".

<a name="limit"></a>**Limit**

[Optional](#options) maximum number of times a badge can be [awarded](#award).

<a name="metadata"></a>**Metadata**

Information contained within a [badge](#badge) that defines it
* Includes name, [description](#description), and links to other important details like the badge's [criteria](#criteria), [evidence](#evidence) and [issuer](#issuer) information.
* You can define the metadata when you create a badge in [BadgeKit](#badgekit).

<a name="milestone"></a>**Milestone**

When someone earns a specific set of [badges](#badge), they can be [awarded](#award) a milestone badge representing this collective achievement.
* This allows [issuers](#issuer) to acknowledge higher-level experiences and skills. Conversely, a milestone badge allows issuer to create smaller, more granular badges that culminate in this badge.
* BadgeKit allows issuers to manage milestone badges.

<a name="multi-use"></a>**Multi-use**

[Claim code](#claim-code) that can [optionally](#options) be used to [issue](#issue) a badge to multiple [earners](#earner).

<a name="options"></a>**Options**

Each badge has a set of options regarding [issue limits](#limit), [claim codes](#claim-code), [time limits](#time) and [uniqueness](#unique) - all of these can be specified in BadgeKit.

<a name="pending"></a>**Pending**

When an [earner](#earner) applies for a badge, this creates a pending [application](#application) in BadgeKit. [Reviewers](#reviewer) can view and [assess](#assessment) pending applications, submitting assessment decisions. An application will remain in the pending list until it is marked as processed via BadgeKit API.

<a name="program"></a>**Program**

Badge [issuers](#issuer) can choose to organize groups of badges into programs. A program can include multiple badges grouped in a logical way.
* A program always belongs to a single [issuer](#issuer).
* An issuer can have multiple programs. 
* A program can include multiple [badges](#badge).
* _An example of a program could be "Rahm's Readers" (through the issuer "Chicago Public Library")._

<a name="publish"></a>**Publish**

Make a [draft](#draft) badge [active](#active) - this can be done in BadgeKit.
* Once a badge is active, [earners](#earner) can [apply](#application) for it
* Some attributes may not be editable when a badge is in published [state](#state).
* In BadgeKit you can carry out several [actions](#actions) on a published badge.

<a name="re-apply"></a>**Re-apply**

[Earners](#earner) can re-apply for badges if an initial [application](#application) is unsuccessful based on the badge [criteria](#criteria).

<a name="review"></a>**Review**

[Assessor](#reviewer) considers whether the [evidence](#evidence) in the badge [application](#application) meets the [criteria](#criteria) for the badge
* Sometimes based on a [rubric](#rubric).
* Reviewers can view badge applications in BadgeKit.

<a name="reviewer"></a>**Reviewer**, **Assessor**, **Mentor**

Person (or software) responsible for checking [evidence](#evidence) to see if it meets badge [criteria](#criteria):
* May involve a [rubric](#rubric) 
* Can be Expert/ Peer/ Self/ Algorithmic
* Reviewers can manage badge [applications](#application) in BadgeKit.

<a name="rubric"></a>**Rubric**

A tool used to [assess](#assessment) badge [criteria](#criteria) in a standardized way
* Aids consistency in review
* Can also be used to check [evidence](#evidence) to see if it meets badge criteria (if the badge requires evidence).

<a name="state"></a>**State**

In BadgeKit, a badge is typically modelled as being in one of these states:
* [Draft](#draft)
* [Active](#active)/ [Published](#publish)
* [Archived](#archive)/ [Inactive](#inactive)

<a name="system"></a>**System**

A collection of issuers, programs and badges connected by a plan/ goal/ idea:
* A system can have multiple [issuers](#issuer), with each issuer potentially issuing badges under multiple [programs](#program).
* A server running BadgeKit could cater to one or more systems.
* _An example system could be a city running an education project in which various institutions act as issuers, e.g. "Chicago Summer of Learning" which could include multiple issuers such as "Chicago Public Libary", which could have multiple programs including "Rahm's Readers"._
* BadgeKit users are given permissions for particular systems - users with access to more than one system can toggle between system contexts using the control at the top of the page whenever logged in.

<a name="tags"></a>**Tags**

When a badge is created, you can add relevant tags to its [description](#description) data
* For the [earner](#earner), badge tags can aid the process of finding badges to [apply](#application) for.

<a name="template"></a>**Template**

A generic [badge](#badge) used to initiate a new [draft](#draft) badge - you can create, edit and use templates in the BadgeKit application:
* A template can be thought of as the blueprint, cookie-cutter or stencil for a new draft badge, you can use any of the elements within it and can edit it however necessary.
* Templates make it easier to remix badge elements and to work on badges collaboratively.
* Templates can include all and only the fields you want to re-use, unlike a finished badge, in which the data must be complete.
* A template, like a draft, can be saved in any state of completion.
* When you use a template, BadgeKit creates a new draft badge, which you can then edit.
* You can share templates between systems, by copying the share URL in the _Action_ section for the template, then copying it into the templates directory for another system.

<a name="time"></a>**Time**

A [badge](#badge) can be associated with an [optional](#options) time constraint for earning it.

<a name="unique"></a>**Unique**

A [claim code](#claim-code) can [optionally](#options) be unique to a single [earner](#earner).

<a name="visuals"></a>**Visuals**

In BadgeKit, [issuers](#issuer) can determine the visuals for a [badge](#badge) by uploading an existing image or [designing](#design) the badge using a set of standard controls.