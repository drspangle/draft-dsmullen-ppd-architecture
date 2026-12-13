---
title: "Privacy Preference Declaration for Home Networks"
abbrev: "PPDArch"
category: info

docname: draft-dsmullen-ppd-architecture-latest
number:
date:
consensus: false
v: 3
# area: AREA
# workgroup: WG Working Group
keyword:
 - privacy preferences
 - home networks
 - internet of things
 - device transparency
venue:
#  group: WG
#  type: Working Group
#  mail: WG@example.com
#  arch: https://example.com/WG
  github: "drspangle/draft-dsmullen-ppd-architecture"
  latest: "https://drspangle.github.io/draft-dsmullen-ppd-architecture/draft-dsmullen-ppd-architecture.html"

author:
 -
    fullname: "Daniel Smullen"
    organization: CableLabs
    email: "d.smullen@cablelabs.com"

 -
    fullname: "Brian Scriber"
    organization: CableLabs
    email: "brian.scriber@computer.org"

informative:
  DNT:
    title: Tracking Preference Expression (DNT)
    target: https://www.w3.org/TR/tracking-dnt/
    date: 2019-01-17
  P3P:
    title: The Platform for Privacy Preferences 1.0 (P3P1.0) Specification
    target: https://www.w3.org/TR/P3P/
    date: 2002-04-16
  DPV:
    title: Data Privacy Vocabulary (DPV), version 2.2
    target: https://w3c-cg.github.io/dpv/2.2/dpv/
    date: 2025-10-31
  ODRL:
    title: ODRL Information Model 2.2
    target: https://www.w3.org/TR/odrl-model/
    date: 2018-02-15

--- abstract

This document describes an architecture for signaling household privacy preferences to devices in home networks through Privacy Preference Declarations (PPDs).  The architecture enables a PPD participant to discover a PPD service endpoint, establish trust in that endpoint through the applicable protocol and security profile, retrieve the applicable household policy instance, and acknowledge receipt of that policy instance.  The acknowledgment establishes that a specific policy instance was made available to the participant; it does not, by itself, assert anything about the participant's subsequent behavior.

--- middle

# Introduction

Internet-connected home devices commonly collect sensitive data, yet the tools
available to households for understanding or controlling that collection are
often fragmented, confusing, or absent. When privacy settings do exist, they
frequently vary widely in semantics and presentation across devices and
services.

The result is a fragmented operational model. Households must manage privacy
through device-specific controls, while vendors and service providers have no
common way to receive household privacy preferences across devices. That lack
of a shared signaling model makes it harder for households to understand which
participants have been presented with which privacy expectations, and harder
for implementers to support interoperable behavior.

{{?RFC7258}} frames mass data collection as a technical threat, urging protocol designers to limit exposure through encryption and data minimization.
While this principle is crucial in adversarial, internet-scale contexts, the model proposed in this document takes a different approach: rather than hiding data flows, it seeks to govern them.
Privacy here is not achieved by making devices blind, but by making user-defined preferences visible to devices and associated services.

This use of privacy is related to, but distinct from, the privacy guidance in {{?RFC6973}}, which emphasizes reduced observability, linkability, and identifiability in protocol design.
Those properties remain important, but PPD focuses on a different home-network problem: a user needs a consistent way to express household privacy preferences and to know that those preferences were made available to participating devices or associated services.
This document is also aligned with the user-agency goals described in {{?RFC8280}}, but it is narrower and more operational.
It describes an architecture for privacy-preference signaling and recordkeeping, not a general framework for human-rights analysis or for constraining device behavior.
Home networks are a significant and operationally important IoT environment.
They commonly place a local administrative boundary around large numbers of devices, many with limited or no end-user interface, making them a concrete target for a privacy-preference signaling architecture.
In this architecture, discovery identifies candidate participant-facing service endpoints.
Trust in a selected endpoint, and in the policy instances it presents, is established separately through the applicable protocol and security mechanisms rather than by discovery alone.
This also addresses an asymmetry common in current deployments: the household user is often required to acknowledge device- or vendor-defined terms, while the household has no comparable way to record that a participating device or associated service was presented with the household's privacy policy.
PPD introduces a reciprocal signaling path in which presentation and acknowledgment of a household policy instance can be recorded by the household domain.
The objective is to provide a coherent architectural basis for devices and associated services to retrieve, acknowledge, and keep current with household privacy preferences within that administrative domain.

Other managed networks could reuse the signaling exchange where they can
identify an authoritative policy source and derive one effective policy per
participant. This architecture specifies the home-network deployment model.


# Conventions and Definitions

{::boilerplate bcp14-tagged}

The terms below define both protocol roles and core concepts used by this architecture.
The definitions of privacy, transparency, and user control are included here because they describe the conceptual scope of PPD rather than separate protocol mechanisms.

## Terminology

Association:
:  The state established when a PPD participant has retrieved the current applicable effective policy and acknowledged receipt of that specific policy instance.

Association freshness:
:  The property that an association remains within the bounded interval, or before the renewal deadline, accepted by the PPD service endpoint for treating that association as current.

Current association:
:  Association state that still corresponds to the latest applicable effective policy for the participant and remains fresh according to the renewal model enforced by the PPD service endpoint.

Effective policy:
:  The policy instance that applies to a particular PPD participant at a particular time, after effective policy derivation has resolved household policy state and any applicable participant-specific inputs.

Effective policy derivation:
:  The logical function, performed by or on behalf of the policy authority, that determines the effective policy instance for a participant.

Household policy:
:  A policy selected or maintained for a home network that represents the household's privacy preferences.

Needs reassociation:
:  A state in which current association cannot be confirmed because the applicable effective policy changed, participant state relevant to effective policy derivation changed, or enough state was lost that the existing association no longer applies reliably.

Network-observed device:
:  A device that is visible to the local network through ordinary network observation but that has not established association through PPD.

Policy acknowledgment:
:  A signal that a PPD participant has received a specific effective policy instance.  A policy acknowledgment is not a statement that the device is compatible with every policy term or that the device will behave in a particular way.

Policy authority:
:  The authoritative source of household policy state and of any inputs used to derive an effective policy for a participant.  The policy authority may be local or remote.  Participants are not required to discover or address the policy authority directly in the baseline architecture.

Policy instance:
:  A specific version or representation of an effective policy that can be identified for acknowledgment and recordkeeping.

PPD participant:
:  A device, or a trusted intermediary such as a backend service acting on behalf of a device, that participates in PPD by retrieving and acknowledging an applicable policy instance.

PPD service endpoint:
:  A participant-facing service, and the baseline discovery target for participants, through which a PPD participant discovers, retrieves, and acknowledges applicable policy instances.

Privacy:
:  In this document, the ability of users to understand and shape how data about them, their household, or their home environment is collected, used, retained, and shared by devices and associated services.

Privacy Preference Declaration (PPD):
:  A structured expression of household privacy preferences that can be discovered, retrieved, and acknowledged by PPD participants.

Reassociation:
:  The process by which a PPD participant recovers from stale association or a needs-reassociation state and re-establishes current association.

Stale association:
:  Association state that still refers to the latest applicable effective policy instance, but whose freshness can no longer be confirmed because renewal did not occur within the bounded interval accepted by the PPD service endpoint.

Transparency:
:  The property that data practices are made visible and understandable to the user, including what data is collected, how it is processed, where it is shared, and what policy preferences apply.

Unmanaged device:
:  A network-observed device that is not known to participate in PPD or is not currently manageable through PPD association.

User control:
:  The ability of a user or household to define privacy preferences and make those preferences visible to devices or associated services in a consistent and actionable way.

# Limitations of Existing Mechanisms

Current mechanisms for managing data privacy within the home environment exhibit limitations.

## Device-specific Configurations

Individual devices often employ unique privacy settings, thereby complicating user management of privacy across the entire network.
This complexity can inadvertently lead to unintended data sharing.

## Ineffective and Unusable User Interfaces

Navigating and configuring privacy settings on individual devices can be a time-consuming and frustrating experience for users.
These ineffective interfaces often lead users to habitually agree to relax their privacy preferences without fully understanding the implications of their decisions.
This fosters a general resignation towards privacy management, making it difficult for users to exert meaningful control over their personal data and ultimately compromising their privacy expectations.

## Relationship to Existing Work

### DNT and P3P

Protocols like Do Not Track (DNT) {{DNT}} and the Platform for Privacy Preferences (P3P) {{P3P}} have not achieved widespread adoption and have proven inadequate for addressing nuanced privacy needs.
These protocols do not provide the participant-specific policy signaling, lifecycle handling, or home-network operational posture needed here.
They also do not provide a practical basis for recording that a participating device or associated service was presented with a household policy instance.

### MUD

Manufacturer Usage Description (MUD) {{?RFC8520}} is the closest existing precedent for device-to-home-network signaling.
MUD is focused on manufacturer-defined network communication intent presented to local network infrastructure.
PPD addresses a different problem: household-defined privacy preference signaling, participant-specific effective policy presentation, and recordkeeping about whether a participant was presented with a current household policy instance.
The two approaches may complement each other in a deployment, but MUD does not provide the privacy-policy lifecycle or recordkeeping model described here.

### Privacy Vocabularies and Policy Models

Vocabulary and policy-expression efforts such as the Data Privacy Vocabulary (DPV) {{DPV}} and the Open Digital Rights Language (ODRL) {{ODRL}} are closer to the content layer than to the signaling layer.
PPD does not attempt to replace such work with a new general-purpose ontology or rights language.
Instead, PPD separates concerns: this architecture defines roles and
lifecycle; {{?I-D.draft-dsmullen-ppd-taxonomy}} defines the core fields and
shared core vocabulary that can map to richer vocabularies; and
{{?I-D.draft-dsmullen-ppd-protocol}} defines the participant-facing signaling
path by which an effective household policy is presented and acknowledged.


# Operational Scenarios

This section describes representative operational cases for the architecture in home-network environments.
The scenarios focus on discovery, association, reassociation, and mixed-participant visibility rather than on user-interface details.

## Initial Discovery and Association

A PPD participant joins the home network and obtains one or more candidate PPD service endpoints through configuration, provisioning, or an optional local-network discovery profile.
In a common home deployment model, the PPD service endpoint is hosted by a residential gateway or equivalent home-network service.
Discovery identifies reachability, not authority.
The participant establishes a secure connection to a selected endpoint, confirms that endpoint through the applicable trust mechanism, retrieves the applicable effective policy instance, and acknowledges receipt of that policy instance.
The PPD service endpoint may present policy derived from a local or remote policy authority without exposing that internal topology to the participant.
At the end of this process, the participant has established association if the current applicable effective policy has been delivered and acknowledged.
The PPD service endpoint also determines the initial freshness state of that association.

## Policy Update and Reassociation

The applicable effective policy changes for a participant.
The PPD service endpoint immediately marks the association as needing
reassociation. The participant can detect the change on its next effective-policy
retrieval or receive a reassociation indication during renewal. The participant
restores current association by retrieving and acknowledging the updated effective
policy instance. {{?I-D.draft-dsmullen-ppd-protocol}} specifies how the endpoint
conveys these indications during participant-initiated exchanges.

## Association Freshness Expiry and Renewal

The applicable effective policy instance is unchanged, but the participant does
not renew within the bounded interval accepted by the PPD service endpoint.
The association becomes stale even though no policy change occurred.
The participant no longer has current association until it completes the
required renewal procedure.
This scenario distinguishes stale association from a needs-reassociation state
caused by a changed policy instance.

## Participant State Change

A participant changes in a way that can affect the applicable effective policy instance, such as a declaration update, capability change, or other state change relevant to effective policy derivation.
The PPD service endpoint determines that current association can no longer be confirmed using existing state alone.
The participant then retrieves and acknowledges the newly applicable effective policy instance.
This scenario keeps the architecture focused on policy signaling and recordkeeping without assuming that every state change requires the same local handling or transport behavior.

## Mixed-Participant Network Visibility

A home network contains both PPD participants and devices that do not participate in PPD.
The household can still use local management functions to distinguish associated participants, participants whose current association cannot be confirmed, and network-observed or unmanaged devices.
This scenario illustrates that non-participating devices are an expected operational reality.
Their presence can inform transparency and local management decisions, but it does not create association or change the baseline signaling role of PPD.


# Goals

## Enhance User Control

* Support a household's ability to define privacy preferences that can be made available consistently across participating devices and associated services.
* Ensure the household does not have to normalize or mentally reconcile each participant's local privacy vocabulary or interpretation strategy in order to express those preferences.
* Provide an architectural basis for recording whether the current applicable policy was made available to a participant.
* Create a reciprocal acknowledgment model in which the household can retain a record that a participant or associated service was presented with, and acknowledged, a specific household policy instance.

## Promote Interoperability

* Establish a standardized mechanism for devices from diverse manufacturers to discover PPD service endpoints, retrieve applicable privacy policies, and acknowledge policy instances.
* Support consistent association and reassociation behavior across heterogeneous participants.

## Enable Flexibility

* Allow deployments to place policy storage and effective-policy derivation locally or remotely without changing the baseline participant-facing contract.
* Leave room for deployment-specific protocol profiles where constrained environments or different operational models require them, including trusted-intermediary participation for devices that cannot satisfy the authentication requirements for direct participation.

## Facilitate Transparency

* Provide a basis for local management functions to distinguish currently associated participants, stale or reassociation-needed participants, and non-participating devices.
* Improve visibility into which participants have been presented with the current applicable policy instance, without implying enforcement of device behavior.


# Scope

This document defines a high-level architectural framework for Privacy Preference Declaration (PPD) in home-network environments.
It focuses on roles, trust boundaries, lifecycle meaning, and operational assumptions for making household privacy preferences available to devices and associated services.

This document does not delve into specific implementation details, such as message formats, data structures, security algorithms, or user interface design.
Furthermore, this document does not define mechanisms that modify device behavior, legal and regulatory considerations, or specific security protocols.
Where this document discusses recordkeeping, that recordkeeping is limited to signaling and recording that an applicable household policy was made available to and acknowledged by a PPD participant.
That recordkeeping can provide a basis for later accountability, audit, or dispute analysis, but this document does not define enforcement behavior or prove subsequent compliance.
That boundary is intentional: the architectural problem addressed here is
interoperable preference signaling and recordkeeping across heterogeneous home
deployments, while enforcement depends on deployment-specific control points,
trust models, and participant capabilities that cannot be assumed uniformly at
the architectural layer.

Specific message formats, transport details, and semantic field definitions
are defined in {{?I-D.draft-dsmullen-ppd-protocol}} and
{{?I-D.draft-dsmullen-ppd-taxonomy}}.


# Architecture Overview

## Assumptions

This document makes the following assumptions:

* Resource Constraints: Participants and home-network components may be
  constrained in processing power, memory, or bandwidth. The architecture
  therefore favors lightweight participant-facing interaction. Where a device
  cannot satisfy the authentication requirements for direct participation, this
  architecture expects indirect participation through a trusted intermediary
  rather than weakening the meaning of direct participation.
* Single User Policy: Each participant is assumed to be governed by one
  effective household policy at a time. Multi-user reconciliation may be
  relevant in some deployments, but it is outside the baseline architecture.
* Endpoint Discovery and Trust: Every participant supports a configured or
  provisioned candidate PPD service origin. Deployments MAY also use
  local-network discovery profiles. Configuration or local-network mechanisms
  can identify candidate service origins, but discovery alone does not establish
  authority. The applicable protocol profile needs a separate way to
  authenticate the selected endpoint and confirm that the policy it presents
  is authoritative for the participant's household context. This keeps the
  baseline architecture link-neutral and does not make Wi-Fi-specific
  onboarding mandatory for all participants.

## Association State and Freshness

This architecture treats the PPD service endpoint as the source of truth for
participant association state.
A participant establishes association when it retrieves and acknowledges a
specific applicable effective policy instance.

Current association exists only when both of the following are true:

* the acknowledged policy instance still corresponds to the latest applicable
  effective policy for that participant; and
* the association remains fresh according to the renewal model enforced by the
  PPD service endpoint.

If the applicable effective policy instance is unchanged but the freshness
interval expires before renewal, the participant enters stale association.
If the applicable effective policy changes, if participant state relevant to
effective policy derivation changes, or if enough state is lost that the prior
association can no longer be trusted, the participant enters a
needs-reassociation state.
In either case, the participant no longer has current association.

Participant-initiated exchanges provide the renewal or recovery path, but they
are not the source of truth for whether association is current.
The PPD service endpoint determines whether a participant is current, stale, or
in needs reassociation.

The diagram shows association transitions as tracked by the service endpoint.
The policy-change transition also applies when a relevant participant state
change or loss of association state requires reassociation.

~~~
[No association] --- receive and acknowledge policy --> [Current]

             freshness expires, policy unchanged
 [Current] -----------------------------------------> [Stale]
     ^                                                   |
     +---------------- successful renewal ----------------+

 [Current] --- policy changes --+
                                v
 [Stale] ----- policy changes --> [Needs reassociation]
                                          |
 [Current] <--- receive and acknowledge --+
                     current policy
~~~

## Discovery and Policy-Authority Boundary

This architecture separates discovery of a participant-facing service endpoint
from trust establishment.
A participant may learn one or more candidate PPD service endpoints through
configuration or local network mechanisms, but discovery alone does not make
any candidate authoritative.
Every participant supports a configured or provisioned candidate PPD service
origin. Deployments MAY also use local-network discovery profiles.
Such profiles may use local naming, default-gateway probing, multicast service
discovery, DHCP-delivered hints, or technology-specific onboarding assistance.
This architecture does not require one universal automatic mechanism, because
deployments and participant capabilities vary.
That keeps discovery link-neutral and avoids hard-coding one Wi-Fi-specific
onboarding model into the baseline architecture.

These mechanisms identify candidate service origins. The companion protocol
uses the origin-level `/.well-known/ppd` resource to confirm PPD support and
obtain a `service_base_uri`.
Protocol operation references are resolved relative to that URI, allowing the
API to use a deployment-selected path prefix. This keeps origin discovery
separate from API path layout.

Before treating a policy instance as authoritative, the participant needs the
applicable protocol profile to authenticate the selected endpoint and confirm
that it is authorized to present policy for the household context.

The participant-facing contract is the PPD service endpoint, not direct access
to the policy authority.
A deployment may place storage, policy combination, and effective policy
derivation behind that service.
When the PPD service endpoint and policy authority are distinct, the deployment
needs to preserve at least:

* authenticity of the effective policy instance presented to the participant;
* integrity of policy-instance identifiers and association-freshness metadata;
* an unambiguous binding between the selected PPD service endpoint and the
  policy authority on whose behalf it presents policy.

These are architectural invariants. Participant-facing transport, metadata
confirmation, and security-profile expectations are defined in
{{?I-D.draft-dsmullen-ppd-protocol}}, while deployment profiles still choose
concrete mechanism details.

## Key Components

User Interface: An interface, such as a mobile app or web portal, that a household uses to create and manage privacy preferences.

PPD Service Endpoint: A participant-facing service through which PPD participants discover, retrieve, and acknowledge applicable policy instances.
In a common home deployment model, this service is hosted by a residential gateway or equivalent home-network service.
A participant may learn candidate PPD service endpoints through configuration or local network discovery, but it treats a selected endpoint as authoritative only after the applicable trust mechanism succeeds.

Policy Authority: The authoritative source of household policy state and any inputs used for effective policy derivation.
The policy authority and PPD service endpoint are logical roles. Both can run
on the same residential gateway, or a gateway can expose the service endpoint
and obtain effective policies from a hosted policy authority. A deployment
with separate components preserves the policy and authority bindings described
above.
A PPD service endpoint can obtain policy from a policy authority without exposing internal storage or computation topology to participants.
Participants are not required to discover or communicate with the policy authority directly in the baseline architecture.

Effective Policy Derivation: The logical function, performed by or on behalf of the policy authority, that determines the applicable policy instance for a participant.

Participant Declarations and Consent Requests: Optional participant inputs that can disclose data-handling declarations or request consent for uses not covered by baseline policy.
These inputs are distinct from the minimal path of policy retrieval and policy acknowledgment.
Where a deployment exposes a coarse comparison result for participant declarations at the protocol boundary, that result belongs on the declaration path rather than in the effective policy or policy acknowledgment objects. That comparison surface is diagnostic only; it is not a baseline negotiation channel, policy-relaxation mechanism, or homeowner-prompt path.

Recordkeeping and Management Mechanisms: Deployment-specific mechanisms for presenting association state, participant status, effective policy views, and network-observed devices to the household.
Such mechanisms are not device-behavior requirements in the baseline PPD architecture.

## Data Flows

This section outlines the high-level interactions between users, PPD
participants, the PPD service endpoint, and the policy authority.

The process begins when a household defines privacy preferences. Those
preferences may express which types of data may be collected, under what
conditions data may be processed or shared, and which retention practices are
acceptable. User-interface design for authoring those preferences is out of
scope. {{?I-D.draft-dsmullen-ppd-taxonomy}} defines the detailed semantic
fields and qualifier families used in the policy representation.

Once created, the preferences are maintained by a policy authority, which may
be local or remote and may include storage, effective-policy derivation, or
both. When a new participant joins the home network, it obtains one or more
candidate PPD service endpoints through configuration or local-network
mechanisms. Discovery identifies reachable candidates, but does not by itself
establish authority. The participant authenticates a selected endpoint
according to the applicable protocol profile, retrieves the applicable policy
instance, and acknowledges receipt of that instance. In some deployments, the
participant is a backend service associated with the device rather than the
local device itself.

The participant-facing contract ends at the PPD service endpoint; any split
between that service and the policy authority is internal to the deployment.
Where those components are distinct, the deployment preserves the authenticity
and integrity of the effective policy instance, policy-instance identifier,
and freshness metadata presented through the service endpoint. Participants
may optionally report declarations at this stage. The service endpoint also
determines the freshness interval or renewal deadline for the resulting
association state.

If a participant seeks to perform actions not permitted under the baseline
policy, it may initiate a consent request workflow. The design and behavior of
that workflow are out of scope here. Future specifications should ensure that
consent interactions are clear, proportionate, and resistant to manipulative
or fatiguing prompting.

Current association is not indefinite.
If the participant does not renew before the freshness interval expires, the PPD service endpoint treats the association as stale even if the applicable effective policy instance is unchanged.
A participant with stale association can restore current association through
renewal if the applicable policy instance is unchanged and the endpoint
accepts renewal. When reassociation is required, the participant restores
current association by retrieving and acknowledging the latest applicable
effective policy instance.

{{?I-D.draft-dsmullen-ppd-protocol}} defines the participant-facing message
formats, baseline machine-readable encoding, and the way association freshness
is conveyed. This architecture remains limited to the signaling and
recordkeeping meaning of those interactions. It does not define how device
behavior is changed by policy, nor how deployments respond when a participant
cannot satisfy a given policy.

## Non-PPD and Network-Observed Devices

Home networks commonly include devices that do not implement PPD, cannot be updated to implement PPD, or are visible only through local network observation.
The architecture treats these devices as expected operational cases rather than exceptional failures.

A local management function can classify such devices as network-observed or unmanaged based on information available within the home network.
That classification can improve household transparency by showing that a device is present even though it has not established association through PPD.
Network observation does not create association, does not imply that the device has received a household policy, and does not imply anything about the device's behavior.

Any local response to unmanaged devices, such as notification, inventory display, or other network management action, is a deployment decision outside the baseline PPD signaling architecture.


# Policy Language

The specific details of the privacy policy language are out of scope for this
document. The policy vocabulary and taxonomy of privacy concepts and
attributes are defined in {{?I-D.draft-dsmullen-ppd-taxonomy}}, including the
compact identifier model, the shared core vocabulary for interoperable comparison, extension
namespaces, and the mapping expectations used by
{{?I-D.draft-dsmullen-ppd-protocol}}.

## Language Requirements

* Human-readable: Policies should be easily understandable by users.
* Machine-readable: Policies should be machine-processable for automated interpretation and signaling.
* Extensible: The language should be flexible enough to accommodate evolving privacy needs and technologies.
* Internationalization-compatible: Policies and identifiers used within them may need to support multilingual environments and non-ASCII characters.

To ensure consistent interpretation and comparison of string-based policy elements, such as device names, labels, or category identifier string handling practices should align with the guidelines defined in {{?RFC8264}}.
This is particularly important when identifiers or user-facing labels are created, stored, or matched across vendors or systems that operate in different locales or character encodings.

# Future Work

This document defines the architectural layer for PPD.
{{?I-D.draft-dsmullen-ppd-protocol}} and
{{?I-D.draft-dsmullen-ppd-taxonomy}} define the participant-facing protocol
and shared semantic model. The remaining future work is therefore in adjacent
areas that this architecture intentionally leaves out of scope.

## Consent Request Workflows

The mechanism by which devices request additional user consent for data uses
not covered by the baseline policy is out of scope. Future specifications
should:

* Define clear constraints to prevent manipulative or fatiguing consent flows (e.g., dark patterns).
* Describe consent interactions that are transparent, infrequent, proportionate, and user-respecting.
* Explore user interface standards or API affordances to preserve meaningful choice.

This is a sensitive area and needs to balance user experience, privacy
expectations, and implementation feasibility.

## Recordkeeping and Local Management

This architecture does not define how devices act on privacy policies or how
departures from policy are detected or remediated.
Future work may include:

* Optional participant status reporting models and device-side implementation expectations.
* Recordkeeping mechanisms for correlating policy delivery and acknowledgment records.
* Deconfliction strategies for devices unable to meet all user-defined constraints.
* Deployment-local management options, such as notifications or inventory display.

## User Interface Design

The user-facing interface used to author, modify, and review privacy preferences is out of scope.
Future design guidance may address:

* User experience design principles for presenting privacy concepts clearly and accessibly.
* Models for progressive disclosure of policy impact.
* Multi-user and household-role-specific control models (e.g., parental vs. administrative roles).

## Interoperability Testing and Reference Implementations

Future work may also include:

* Development of reference implementations of the PPD protocol, PPD service endpoint, and policy-authority components.
* Interoperability testing across devices and vendors.
* Conformance guidelines and self-certification procedures.


# IANA Considerations

This document has no IANA actions.


# Internationalization Considerations

In contexts where privacy preferences or taxonomy elements involve user-facing or vendor-defined string identifiers, additional work may be required to:

* Define string normalization and comparison rules, particularly for internationalized text.
* Support identifier consistency across diverse vendors and locales.
* Consider alignment with {{?RFC8264}} for handling Unicode-aware identifiers in a secure and interoperable way.


# Security Considerations

For a privacy framework to be effective, it needs to support the expression of user preferences and protect those preferences during transmission, retrieval, and acknowledgment.
This section outlines safeguards for confidentiality, authenticity, integrity, and metadata minimization during PPD operations.

## Secure Policy Dissemination

Communication between PPD participants and the PPD service endpoint needs protection against unauthorized access and tampering.
When the PPD service endpoint and policy authority are distinct, deployments also need to preserve policy authenticity and integrity across that boundary.
Discovery mechanisms can identify candidate PPD service endpoints, but discovery alone is not sufficient to establish that an endpoint is authorized to present household policy.
{{?I-D.draft-dsmullen-ppd-protocol}} defines explicit participant-facing
security profiles and the accountability properties they need to provide.
Future deployment profiles still need to identify concrete cryptographic
mechanisms, such as encryption and mutual authentication, so that legitimate
participants can retrieve privacy policies and detect modification.
Those deployment profiles also need to protect the binding between the authenticated participant-facing service endpoint and the policy state it presents.

## Anonymity and Metadata Protection

Even when privacy policies themselves do not contain sensitive personal information, the act of retrieving or acknowledging a policy can reveal characteristics about the household, such as the types of devices in use, specific user preferences, or behavioral patterns over time.
{{?RFC7258}} cautions against protocol designs that expose unnecessary metadata, treating the accumulation of such information as a legitimate technical threat.
This framework takes that warning seriously: metadata exposure during policy retrieval and device onboarding needs to be minimized to avoid turning privacy infrastructure into a new source of privacy leakage.
Concepts from {{?RFC9577}} may help inform this effort. {{?RFC9577}} introduces techniques for authorization without identification, enabling a client to prove it is authorized without revealing who it is.
While {{?RFC9577}} is optimized for pseudonymous web authentication over the public internet and assumes a centralized token issuer model, its core ideas, particularly around unlinkable token presentation, could be adapted to the PPD protocol to reduce metadata correlation and minimize household identifiability during policy exchanges.
However, this needs careful analysis, as the assumptions of {{?RFC9577}} do not fully align with the goals or context of a local, user-governed home network.

## Policy Integrity

Devices need assurance that the policy retrieved is authentic and unaltered.
Integrity protections, such as digital signatures, are necessary to ensure that users' preferences cannot be tampered with in transit or at rest by other devices, malicious actors, or misconfigurations.
If policy is obtained through a participant-facing service from a distinct policy authority, integrity protections also need to cover the policy-instance identifier and any freshness metadata presented through that service.

## Device Authentication

Devices participating in the privacy framework need an authentication model before accessing the PPD service endpoint.
This limits policy dissemination to known, authorized participants and helps users maintain trust in the integrity of their home network's privacy relationships.
If the PPD service endpoint and policy authority are distinct, the deployment also needs a way to preserve the authenticity of policy state presented through the participant-facing service.
By aligning with the concerns raised in {{?RFC7258}} and incorporating ideas from {{?RFC9577}} where appropriate, this framework seeks to protect users not only from overt data collection, but also from silent inference and passive metadata surveillance.
At the same time, it avoids treating anonymity as an end in itself.
The goal is to support privacy with recordkeeping, where user-defined preferences are signaled consistently, devices are identifiable only as much as necessary for the exchange, and the user retains visibility into what occurs within their domain.

## Policy Acknowledgment and Recordkeeping

PPD participants need a way to acknowledge receipt of the applicable privacy policy instance.
This acknowledgment should be recorded and verifiable so that the household can determine which participants have seen the current policy.
The record needs to bind the participant identity, the acknowledged policy instance, and the time or sequence context in which the acknowledgment was made.
For devices that rely on a backend service, the record also needs to distinguish between acknowledgment by the local device and acknowledgment by the backend service acting on behalf of that device.
This record is important because it creates a reciprocal acknowledgment path.
In many current deployments, the household user is asked to acknowledge device or vendor policy terms, but there is no comparably strong household-controlled record that the participant was presented with the household's own privacy policy.
An authenticated and integrity-protected acknowledgment record allows the household to show that presentation and acknowledgment occurred, which can support later accountability or review even when the architecture does not define automated enforcement.
{{?I-D.draft-dsmullen-ppd-protocol}} defines baseline acknowledgment
semantics and the protection properties acknowledgment mechanisms need to
provide. Future deployment profiles still need concrete mechanisms that remain
practical for constrained home-network devices.
At minimum, the selected mechanism needs to provide:

* participant authentication sufficient to bind the acknowledgment to the device or backend service that made it;
* policy-instance integrity so that the acknowledged policy can be identified unambiguously;
* freshness or sequencing so that an old acknowledgment cannot be replayed as evidence of current association;
* verifiability sufficient for the acknowledgment record to function as a protected receipt of policy presentation and acknowledgment; and
* a way to retain or export the acknowledgment record without exposing more household metadata than necessary.

A policy acknowledgment is not, by itself, an assertion about subsequent device behavior.
Any local response to non-participation or other local observations is outside the baseline signaling mechanism defined by this architecture.

--- normative

--- informative
