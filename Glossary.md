Welcome to the BadgeKit glossary! Below you will find definitions of terms related to BadgeKit and to Open Badges in general. If you're using the BadgeKit hosted site or working with the APIs, these definitions should help you to gain a clear sense of the concepts and processes in a badging system.

The glossary is split into: [nouns/ adjectives](#badges) and [verbs](#badging). Definitions link to each other, so you can explore the meanings of related terms in a logical way.

## BADGES 
*nouns/ adjectives*

<a name="actions"></a>**Actions**

* In BadgeKit, you can carry out actions on [published](#publish) badges, you can:
 * [review](#review) [applications](#application) for the badge
 * [issue](#issue) the badge by email or [claim code](#claim-code)
 * view claim codes
 * copy the content of the badge into a new [draft](#draft)
 * [archive](#archive) the badge.

<a name="active"></a>**Active**

* A [published](#publish) badge [available](#available) for earning.

<a name="application"></a>**Application**

* [Earners](#earner) submit badge applications together with any relevant supporting [evidence](#evidence). [Reviewers](#reviewer) [assess](#assess) badge applications, referring to badge [criteria](#criteria).

<a name="archived"></a>**Archived**

* A [badge](#badge) not currently [active](#active) or [available](#available) to earn.

<a name="assertion"></a>**Assertion**

* An assertion is a JSON-structured representation of the data for a specific [badge](#badge) that has been [awarded](#award). The assertion for a badge includes various data items required by the Open Badges Specification. 
 * Required data items in an assertion include: a unique ID; the recipient; the badge URL; verification data; the issue date. 
 * Assertions can optionally also include: the badge image; an evidence URL; an expiry date.
 * An assertion can be stored in a hosted file or can comprise a signed JSON representation returned from the issuer API.

<a name="available"></a>**Available**

* An available badge is one [earners](#earner) can [apply](#apply) for.

<a name="backpack"></a>**Backpack**

* A tool used to [collect](#collect), [share](#share) and display earned [badges](#badge).

<a name="badge"></a>**Badge**

* A digital representation of a skill, learning achievement or experience. Badges can represent competencies and involvements recognized in online or offline life. Each badge is associated with an image and some [metadata](#metadata). The metadata provides information about what the badge represents and the evidence used to support it.
* [Earners](#earner) can display their badges online and can [share](#share) badge information through social networks.
 * Badge Class: A badge published by the issuer
 * Badge Instance: An issued badge unique to the badge earner.

<a name="claim-code"></a>**Claim code**

* A code created by an [issuer](#issuer) and given to an [earner](#earner) when they earn the badge. The earner can take the code and [claim](#claim) the open badge associated with that code. 
 * Claim codes can be [unique](#unique) to the [earner](#earner) or [multi-use](#multi-use) so that many different earners can use a code to claim the badge.

<a name="consumer"></a>**Consumer**

* The consumer is someone viewing a badge [awarded](#award) to an [earner](#earner)
 * Examples could include colleagues, peers and potential employers.

<a name="criteria"></a>**Criteria**

* A definition of the requirements for earning a [badge](#badge)
 * A badge may be associated with multiple criteria
 * Criteria can be required or not
 * Criteria must be associated with a description and indication of acceptable [evidence](#evidence).

<a name="description"></a>**Description**

* Badges are accompanied by descriptions when they are listed, shared and displayed.
 * Each [badge](#badge) can include a short tag-line, a description for [earners](#earner) and one for [consumers](#consumer).

<a name="directory"></a>**Directory**

* An interactive listing of badges
 * Includes [templates](#template), [drafts](#draft), [published](#publish) and [archived](#archived).

<a name="draft"></a>**Draft**

* A saved [badge](#badge) that's not yet [active](#active).

<a name="earner"></a>**Earner**

* A person who has met the necessary requirements to earn a [badge](#badge).

<a name="evidence"></a>**Evidence**

* Submitted proof that an [earner](#earner) meets the [criteria](#criteria) for a badge they are [applying](#applying) for
 * Can be links, text, images, and other media.

<a name="feedback"></a>**Feedback**

* When an [assessor](#reviewer) decides whether or not an applicant has met the [criteria](#criteria) for a badge, they can forward feedback regarding the decision
 * Depending on whether the [earner](#earner) is under 13 or not, the feedback will be a set of pre-canned messages or come free-form. 

<a name="group"></a>**Group**

* An [optional](#options) set of related [badges](#badge).

<a name="issuer"></a>**Issuer**

* Person or organization who offers badges and [issues](#issue) them to [earners](#earner)
 * Sometimes the issuer is also the [reviewer](#reviewer).

<a name="limit"></a>**Limit**

* [Optional](#options) maximum number of times a badge can be [awarded](#award).

<a name="metadata"></a>**Metadata**

* Information contained within a [badge](#badge) that defines it
 * Includes name, [description](#description), and links to other important details like the badge's [criteria](#criteria), [evidence](#evidence) and [issuer](#issuer) information.

<a name="milestone"></a>**Milestone**

* When someone earns a specific set of [badges](#badge), they can be [awarded](#award) a milestone badge representing this collective achievement.
 * This allows [issuer](#issuer) to acknowledge higher-level experiences and skills. Conversely, a milestone badge allows issuer to create smaller, more granular badges that culminate in this badge.

<a name="multi-use"></a>**Multi-use**

* [Claim code](#claim-code) that can [optionally](#options) be used to [issue](#issue) a badge to multiple [earners](#earner).

<a name="options"></a>**Options**

* Each badge has a set of options regarding [issue limits](#limit), [claim codes](#claim-code), [time limits](#time) and [uniqueness](#unique).

<a name="pending"></a>**Pending**

* When an [earner](#earner) applies for a badge, this creates a pending [application](#application) in BadgeKit. [Reviewers](#reviewer) can view and [assess](#assess) pending applications in BadgeKit, submitting assessment decisions.

<a name="program"></a>**Program**

* Badge [issuers](#issuer) can choose to organize [groups](#group) of badges into programs. A program can include multiple badges grouped in a logical way.

<a name="published"></a>**Published**

* An [active](#active) badge available for [earning](#earn).
 * In BadgeKit you can carry out several [actions](#actions) on a published badge.

<a name="reviewer"></a>**Reviewer (also Assessor, Mentor)**

* Person or software responsible for checking [evidence](#evidence) to see if it meets badge [criteria](#criteria) 
 * May involve a [rubric](#rubric) 
 * Can be Expert/ Peer/ Self/ Algorithmic.

<a name="rubric"></a>**Rubric**

* A tool used to [assess](#assess) badge [criteria](#criteria) in a standardized way
 * Aids consistency in review
 * Can also be used to check [evidence](#evidence) to see if it meets badge criteria (if the badge requires evidence).

<a name="system"></a>**System**

* A collection of different items (badges, criteria, rubrics, etc) connected by a plan/ goal/ idea that often yields a sum greater than its parts
 * Multiple [issuers](#issuer) can function within a single system, with each issuer potentially issuing badges under multiple [programs](#program).
 * An example system could be a city running an education project in which various institutions act as issuers.

<a name="tags"></a>**Tags**

* When a badge is created, you can add relevant tags to its [description](#description) data
 * For the [earner](#earner), badge tags can aid the process of finding badges to [apply](#apply) for.

<a name="template"></a>**Template**

* A generic [badge](#badge) used to initiate a new [draft](#draft) badge 
 * A template can be thought of as the blueprint, cookie-cutter or stencil for a new draft badge, you can use any of the elements within it and can edit it however necessary.
 * Templates make it easier to remix badge elements and to work on badges collaboratively.
 * Templates can include all and only the fields you want to re-use, unlike a finished badge in which the data must be complete.
 * A template, like a draft, can be saved in any state of completion.

<a name="time"></a>**Time**

* A [badge](#badge) can be associated with an [optional](#options) time constraint for earning it.

<a name="unique"></a>**Unique**

* A [claim code](#claim-code) can [optionally](#options) be unique to a single [earner](#earner).

## BADGING 
*verbs*

<a name="apply"></a>**Apply**

* [Earner](#earner) submits [evidence](#evidence) to demonstrate that they have earned a [badge](#badge).

<a name="approve"></a>**Approve**

* [Earner](#earner) is [assessed](#assess) as having met the badge [criteria](#criteria).

<a name="archive"></a>**Archive**

* Make a currently [active](#active) badge no longer active
 * [Archived](#archived) badges cannot be earned while they are [inactive](#inactive).

<a name="assess"></a>**Assess** 

* The process of [reviewing](#review) [evidence](#evidence) (when evidence is required) to decide whether an [earner](#earner) has met the [criteria](#criteria) for a badge
 * Assessment can sometimes involve a [rubric](#rubric), defined within the badge [metadata](#metadata).

<a name="award"></a>**Award**

* Non-technical term for [issuing](#issue)
 * Alternatives include Present, Confer, Grant.

<a name="claim"></a>**Claim**

* [Earner](#earner) carries out necessary steps to connect an earned [badge](#badge) to their identity.
 * Follows receipt of [claim code](#claim-code).

<a name="collect"></a>**Collect**

* [Earners](#earner) can collect [awarded](#award) badges and display them in [backpacks](#backpack).

<a name="design"></a>**Design**

* When an [issuer](#issuer) creates a new badge, they can configure the data associated with it and its [visual](#visuals) appearance.

<a name="earn"></a>**Earn**

* When an [earner](#earner) meets the [criteria](#criteria) to be awarded with a badge, sometimes by submitting [evidence](#evidence).

<a name="inactive"></a>**Inactive**

* When a badge is [archived](#archive) it becomes inactive, and can no longer be earned.

<a name="issue"></a>**Issue**

* Connecting a badge to a person
 * Non-technical term: [award](#award)

<a name="publish"></a>**Publish**

* Make a [draft](#draft) badge [active](#active) 
 * Once a badge is active, [earners](#earner) can [apply](#apply) for it
 * Some attributes may not be editable when a badge is in published state.

<a name="re-apply"></a>**Re-apply**

* [Earners](#earner) can re-apply for badges if an initial [application](#application) is unsuccessful based on the badge [criteria](#criteria).

<a name="review"></a>**Review**

* [Assessor](#reviewer) considers whether the [evidence](#evidence) in the badge [application](#application) meets the [criteria](#criteria) for the badge
 * sometimes based on a [rubric](#rubric).

<a name="share"></a>**Share**

* [Earners](#earner) can share [awarded](#award) badges through social media.
* [Issuers](#issuer) can share [draft](#draft) badges for input from colleagues or other parties.

<a name="verify"></a>**Verify**

* Confirmation that a specific badge was [awarded](#award) by the [issuer](#issuer) to a specific person.

<a name="visuals"></a>**Visuals**

* [Issuers](#issuer) can determine the visuals for a [badge](#badge) by uploading an existing image or [designing](#design) the badge using a set of standard controls.
