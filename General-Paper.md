# A Network Managed Autonomous Decision-making Agent


Table of Contents
-----------------

-   [Overview](#overview)
    -   [Vega Project](#the-vega-project--disrupting-the-hierarchical-governance-paradigm)
    -   [Continuous Decision Rewards](#continuous-decision-rewards)
    -   [Proposals](#proposals)
    -   [Shelling Points](#shelling-points)
    -   [Vega Token](#vega-token)
-   [Applications]
    -   [Vega Fund](#the-vega-fund--reinventing-investment-pooling)
    -   [Democracy With Accountability](#digital-democracy-with-accountability-and-a-meritocracy-overlay)
    -   [Resistance Is Futile](#resistance-is-futile)
    -   [Token](#vega-tokens)
-   [Applications](#applications)
    -   [Information Marketplace](#information-marketplace)
    -   [Decision Marketplace](#decision-marketplace)
    -   [Diversification Mechanism](#diversification-mechanism)
    -   [Subscription Service](#subscription-service)
    -   [An Autonomous CEO](#an-autonomous-ceo)
-   [Conclusion](#conclusion)


# Overview


## The Vega Project – Disrupting The Hierarchical Governance Paradigm

The Vega Project (“Vega”) is an effort to create a generalizable system which enables coordinated action for a group of participants based on the decentralized decisions of the individual participants who make up
the group. At its core, Vega is a platform running on distributed ledger technology (aka blockchain) – essentially, database software running on global, decentralized computing networks such as Ethereum, EOS, Tezos and Roostock. 

Using smart contracts, the Vega Project can: **(a)** enable any participant to introduce proposals to the group, **(b)** enable any participant to support and vote on proposals that have been made by other participants, and **(c)** track the impact of active participants’ decisions on the achievement of the group’s objectives over time. Through the implementation of consensus rules and a carefully designed incentive structure, Vega enables individuals to apply swarm intelligence in the pursuit of their shared objectives, harnessing the wisdom of the crowd to make group decisions for the purpose of maximizing the benefits to the individual participants. Vega is essentially a system for effective digital democracy, which enables any group to manage itself strictly through the consensus of individual actors, provided only that the group is able to establish shared objectives that are clearly and unambiguously defined; precise metrics for assessing the group’s performance in achieving its objectives; and effective incentive structures that properly align the interests of individual participants with the shared interests of the group, all without any centralized control. 


## Continuous Decision Rewards

Active participants are rewarded through the process of "Continuous
Decision Rewards." This is how Vega is able to create a democratic
voting structure that holds participants accountable for decisions made
over time. This creates a decision model that will tend to perform
better than group deliberations, opinion polls, and expert
prognostications because the presence of monetary risk and reward
provides a great motivation for voters to become informed about their
decisions. You can think of voting in Vega as similar to betting: you
are forced to take risks and either earn rewards or suffer from
penalties based on the outcome of the event. In essence, it's an
incentive structure to promote greater performance of the fund and
create opportunity for individual profit.

The following diagram illustrates the simple mechanism through which
Continuous Decision Rewards are determined. Market "Gain" is the
potential or actual profitability of a proposal within the fund over a
given period (yet to be determined), **regardless of whether the
proposal was executed or not**. A "yes" vote for a proposal resulting in
a Gain or a "no" vote for one resulting in a loss (no Gain) yields a
positive reward. A "no" vote for a proposal resulting in a Gain or a
"yes" vote for one resulting in a loss results in a penalty.


[![Offer_Tree](https://image.ibb.co/h8TvqF/Reward_Tree.png)]()


### Voting Process

**1. Deposit** First, a participant deposits tokens into a voting
contract. `deposit(uint _tokens)`

**2. Vote** Once tokens are deposited, a participant may vote for or
against any pending offer by proving the ID of the offer, with how many
tokens allocated, the position of support and a hash used to make the
voting blind.
`vote(uint _offerId, uint _tokens, bool _support, bytes32 _hash)`

**3. Withdrawal** If a participant wishes to collect the tokens
deposited and any tokens gained from a Decision, Rewards can be
transferred by creating a withdrawal transaction.
`withdrawal(address _who, uint _tokens)`

### Formulas

V<sub>m</sub> = Vote Multiple

T<sub>a</sub> = Approved Tokens

T<sub>d</sub> = Denied Tokens

T<sub>t</sub> = Total Tokens = T<sub>a</sub> + T<sub>d</sub>

| Description                      | Formula                       |
|----------------------------------|-------------------------------|
| Vote Multiple of Approved Tokens | V<sub>m</sub> (T<sub>a</sub>) = 1 ÷ (T<sub>a</sub>) ÷ (T<sub>t</sub>) |
| Vote Multiple of Denied Tokens   | V<sub>m</sub> (T<sub>d</sub>) = 1 ÷ (T<sub>d</sub>) ÷ (T<sub>t</sub>) |

C<sub>v</sub> = Current Value

P<sub>c</sub> = Proposal Cost

P<sub>r</sub> = Proposal Return = C<sub>v</sub> - P<sub>c</sub>

ROD = Return On Decision = (C<sub>v</sub> - P<sub>c</sub>) ÷ P<sub>c</sub>

O<sub>p</sub> = Outcome Positive

O<sub>n</sub> = Outcome Negative

| Description | Formula                                                      |
|-------------|--------------------------------------------------------------|
| Outcome Positive | `if (ROD > 0): return true; if (ROD == 0): return undefined` |
| Outcome Negative   | `if (ROD < 0): return true; if (ROD == 0): return undefined` |

T<sub>b</sub> = Token Balance

T<sub>r</sub> = Token Rewards (can be positive or negative)

| Description                        | Formula                                           |
|------------------------------------|---------------------------------------------------|
| Token Rewards of "ToApprove" voter | T<sub>r</sub> (ToApprove) = (T<sub>b</sub>) * (V<sub>m</sub> (T<sub>a</sub>)) * (ROD) |
| Token Rewards of "ToDeny" voter    | T<sub>r</sub> (ToDeny) = (T<sub>b</sub>) * (V<sub>m</sub> (T<sub>d</sub>)) * (ROD)    |

Payout of tokens = tokens paid to a voting address

New tokens minted = a number of tokens minted for a given rewards event.

Payout of tokens = New tokens minted = T<sub>r</sub> (address) ÷ Σ [T<sub>r</sub>(address)]


## Proposals
## Proposals - Decision-Making Framework

Vega Fund executes all actions through proposals. These actions might
include the creation of a request to fund a project, a call for the sale
of a token, or an appeal against a change to the current voting quorum.
There are two categories of proposals: *Financial* and *Structural*.
Because they are used to make different kinds of decisions, each
proposal has different input fields. Proposals form a kind of
decision-making framework that drives the action of Vega.

### Base Proposal Structure

All proposal types share certain essential elements. This means that
every core proposal will include a name, a description, and a duration.
The duration of any core proposal is its pending state, which must last
for a minimum of 7 days, or a maximum of 30 days (calculated in blocks).
The minimum duration exists so that if a bad actor creates a malicious
proposal, participants have enough time to deny the proposal before it
causes a problem. Conversely, decisions should be made reasonably
swiftly, so the maximum duration of 30 days is imposed.

| Field       | Description                                                                                                               | Data Type |
|-------------|---------------------------------------------------------------------------------------------------------------------------|-----------|
| Name        | A way to identify the title of the offer.                                                                                 | `bytes32` |
| Description | Any string, and or an IPFS path, URL, etc.                                                                                | `string`  |
| Duration    | Time the offer will be available for. Must be a minimum of 7 days, and a maximum of 30 days (calculated in block numbers) | `uint`  |

### Proposal States

Proposals have five possible states: *Pending, Failed, Approved,
Denied,* and *Executed*.

[![Offer_Tree](https://image.ibb.co/fwPJsv/Offer_Tree.png)]()

-   **Pending:** a proposal that has not yet reached its expiration, and
    therefore has yet to be processed.

-   **Failed:** a proposal that has not received enough tokens to reach
    the minimum quorum.

-   **Approved:** a proposal that has met the quorum and received more
    positive votes than negative, but has not yet been executed.

-   **Denied:** a proposal that has met the quorum and received more
    negative votes than positive, and therefore will not be executed.

-   **Executed:** a proposal that has been *Approved* and its actions
    are completed.


### Financial

Financial proposals are used to drive financial actions within Vega.
They are intended to be simple and only impose a few types of data
input. The reason for the simplicity of these proposals is the ability
to generalize the framework so that more complex decisions can be made
with other contracts. Generalization of these proposals is important.
For example, an "Allocation" proposal could actually send tokens to an
options contract, exchange contract, or token launch contract.

**Allocation proposal** Allocation proposals send assets (tokens) held
by Vega to another contract or address. This contract could be a token
sale, prediction market, exchange, or lending contract for example.

| Field    | Description                                                         | Data Type |
|----------|---------------------------------------------------------------------|-----------|
| Contract | The contract the tokens will be sent to.                            | `address` |
| Token    | The token used in the transaction. If not defined default to Ether. | `address` |
| Amount   | The number of tokens to send.                                       | `uint`    |

**Request proposal** Request proposals are used to allow other contracts
or accounts to hire Vega. Tokens used in a request proposal give Vega
the right to all of the features defined by their contract; however,
Vega cannot spend them through an Allocation proposal. You can think of
these proposals as almost the reverse of an Allocation proposal. They
give Vega the right to manage tokens on behalf of another entity, in
exchange for some kind of contract.

| Field    | Description                                                         | Data Type |
|----------|---------------------------------------------------------------------|-----------|
| Contract | The contract the tokens will be sent to.                            | `address` |
| Token    | The token used in the transaction. If not defined default to Ether. | `address` |
| Amount   | Defines a number of tokens to send.                                 | `uint`    |

### Structural

Structural proposals are used to redefine and improve the structure of
the Vega Fund. These proposals are used to make decisions regarding
topics such as internal governance mechanisms, voting quorums, fees,
inflation, metrics, etc. It is important to allow for structural change,
given that launched code is permanent; therefore, there must be
predefined proposals to allow for this change. For example: in a
situation where the initially established metric is the average of
Bitcoin and Ether, and perhaps Bitcoin is suddenly no longer a viable
currency, the metric can be changed to reflect the new market situation
accurately.

**Metric proposal** Metric proposals are used to establish the desired
outcome of the group (the objective).

| Field  | Description             | Data Type |
|--------|-------------------------|-----------|
| Metric | Defines the new metric. | `bytes32` |

**Rewards proposal** Rewards proposals are used to establish rules
around incentive rewards.

| Field                   | Description                                                                       | Data Type |
|-------------------------|-----------------------------------------------------------------------------------|-----------|
| Event                   | Sets when and how often decision reward events take place based on a block count. | `uint`    |
| Reporting               | Sets the total available fee for all reporters during an event.                   | `uint`    |
| Vesting Event           | Defines how often a vesting event occurs.                                         | `uint`    |
| Vesting                 | Sets the vesting percentage that occurs at each event.                            | `uint`    |
| Required Vesting Events | Sets the minimum amount of events a voter must vest before a withdrawal.          | `uint`    |

**Quorum proposal** Quorum proposals are used to establish the minimum
amount of tokens needed to execute an offer.

| Field  | Description             | Data Type |
|--------|-------------------------|-----------|
| Quorum | Defines the new quorum. | `uint`    |

**Deposit proposal** Deposit proposals establish the required deposit
amount for a core proposal to be created.

| Field   | Description                     | Data Type |
|---------|---------------------------------|-----------|
| Deposit | Defines the new deposit amount. | `uint`    |

**Finders Fee proposal** Finders Fee proposals establish the reward a
finder should receive for a proposal that is approved.

| Field    | Description                                                  | Data Type |
|----------|--------------------------------------------------------------|-----------|
| Fee      | Defines the new finders fee.                                 | `uint`    |
| Multiple | Defines the new multiple from the initial creator's deposit. | `uint`    |



## Shelling Points

Schelling points, sometimes called "focal points" in game theory,
describe a solution for multiple actors to find a common point when
there is a lack of communication.

"Schelling himself illustrated this concept with the following problem:
"Tomorrow you have to meet a stranger in NYC. Where and when do you meet
them?" This is a coordination game, where any place and time in the city
could be an equilibrium solution. Schelling asked a group of students
this question, and found the most common answer was "noon at (the
information booth at) Grand Central Terminal". There is nothing that
makes Grand Central Terminal a location with a higher payoff (you could
just as easily meet someone at a bar or the public library reading
room), but its tradition as a meeting place raises its salience and
therefore makes it a natural "focal point"." \[Wikipedia\]

The idea of using Schelling points in various blockchain projects is not
new. This solution is used in the SchellingCoin protocol defined by
Vitalik Buterin. The prediction market platform Augur uses Schelling
points to enable accurate reporting of event outcomes. Vega uses
Schelling points as a way for participants to provide external data,
without using a centralized oracle system. This design is highlighted in
a blog post by Vitalik Buterin in 2014, describing a decentralized
oracle system.

### Reporting Process

**1.** Reporters submit a hash for a given value of a proposal during
the first 100 blocks of the reporting period.
`sha3(10000000, 0x0125) = 153a3b..`

**2.** Reporters submit the value in the second 100 blocks of the
reporting phase to reveal the value they provided during the first 100
block reporting period. `value = 10000000`

**3.** A contract validates the submitted values by looking at the
corresponding hash and making sure there is no difference from the first
hash in step (1).
`validValue = 10000000; if sha3(10000000, 0x0125) = 153a3b`

**4.** Sort the valid values. The number of tokens deposited per address
is used to weight the given value.

**5.** Addresses that provided valid values in the "Range" are
considered for voting rewards, addresses that submitted values outside
of the "Range" are penalized and a portion of their rewards are burned.

-   Users are randomly assigned the proposals they are allowed to report
    on: this prevents collusion attacks.

-   Users deposit tokens before they are allowed to report: this creates
    a penalty for bad reporting.

-   Every address that reported within the allowed range is able to
    collect reporting rewards.

-   Rewards are proportionally distributed to the participants in the
    reporting process based on how much each address deposited.
























### The Vega Fund – Reinventing Investment Pooling

The initial application of Vega is the Vega Fund ("The Fund”): an actively crowd-managed, autonomous, and decentralized investment fund focused on investments exclusively in the crypto/blockchain asset class. The Vega Fund is Vega Project-based software that enables individual participants to commit capital (initially in the form of Ether – ETH) into a shared capital pool, which will then be held as an Ethereum smart contract. Capital committed to the Vega Fund will be invested in various on-chain assets, such as cryptocurrencies and other blockchain-based tokens issued by third parties, with all investment decisions being based upon the independent voting of participants in the Fund. The Vega Fund software embodies a set of transaction protocols, group decision-making rules, and incentive structures which, all combined, create a system for effective pooling of investments. This enables individual investors to achieve superior investment returns on capital invested in the blockchain asset class, an asset class which is currently very difficult for individual investors to access successfully.

Participants in the Vega Fund choose to commit their capital to the Fund and, thereby, to delegate investment authority to the decentralized group decision-making rules. Each participant in the Fund benefits from: **(a)** global, 24/7 deal sourcing, providing access to investment opportunities which otherwise would not be available, **(b)** the collective wisdom of the group for due diligence (taking advantage of a worldwide knowledge base, as well as the combined research and analysis efforts of all the other participants, who have skin in the game and whose economic interests are well aligned), and **(c)** the diversification of risk, which results from the group’s pooling of capital and sharing in a wide variety of separate, independent investments.

Each member of a Vega Fund shares in the investment returns of a Fund based upon the participant’s prorata share of the Fund’s total capital, as group investments increase the value of Vega Fund Tokens. Additionally, each participant can take advantage of the opportunity to earn additional incentive rewards in the form of Fund Tokens in exchange for active proposal-creation and voting participation, if such participation contributes to the group’s overall success. Fund Token rewards are further distributed to participants who provide relevant and accurate data on the performance of fund assets, based on reporting to a Fund's decentralized oracle database. Overall, Vega Fund software will have ample opportunity for return on investment, regardless of the level of participation.

### Vega Open - Expanding The Power of the Fund

Vega Open is phase two of the Vega Fund, which is to implement an open end mutual fund that will be exclusively managed by the Vega Fund.


### Digital Democracy with Accountability and a Meritocracy Overlay

Each participant in the Vega Fund shares in the investment returns of
the Fund based upon his or her pro rata share of the Fund’s total
capital. More importantly, each participant can take advantage of the
opportunity to earn additional incentive rewards in exchange for active
participation in the Fund, to the extent that such participation
contributes to the group’s overall success. Participants are not
required to be active. However, incentive rewards are available to
active participants, based upon three types of contributions:

**(a)** the creation of investment proposals (which are made available to
the group), for which participants earn rewards and penalties based upon
each proposal's actual returns;

**(b)** participation in votes on investment proposals, also with incentive
rewards and penalties based on each proposal's returns;

**(c)** the provision of performance-tracking services rendered to the group
in the form of data reporting on the Fund's assets, rewarded through
payment for these services.

\[Notes regarding the structure of incentives for active participants:

The Fund will specify the required format and other parameters for
investment proposals which can be submitted for group consideration.
Also, in order to discourage low-quality proposals, the Fund will likely
impose some sort of economic penalty upon participants who make
proposals that are ultimately disapproved by the group.\]

It is intended that participants will receive positive rewards for
having voted to approve investment proposals that turn out to be good
investments for the group, as well as for having voted to reject
investment proposals that turn out to be poor investments for the group
(or that would have turned out to be poor investments had they been
approved by the group).

Also, an active participant will be penalized through the reward system
in cases where he or she voted to approve an investment proposal that
turns out to be a poor investment for the group, or when the participant
voted to disapprove an investment that turns out to be good investment
for the group (or that would have turned out to be a good investment if
it had been approved by the group).

In other words, the intent is to reward the participant for having
expressed good investment judgment, insight, and wisdom (as revealed by
subsequent actual market returns) for each investment decision,
regardless of whether the participant’s vote corresponded to the
decision of the group or not. This is a critical element of the
incentive structure, since it rewards independent thinking, regardless
of the popularity of each decision. Independent thinking is essential to
the “wisdom of the crowd” concept actually working in practice.

As a side note, for each investment decision, the system must not allow
individual participants to see the votes of the other participants until
the voting period for the investment decision has closed (i.e., blind
voting is required in order to avoid the adverse influence of “group
think”).

Voting rewards will be based on calculations of return-on-decision, but
the rewards may be implemented through block rewards that are issued
probabilistically, in a manner similar to what is contemplated under
proof-of-stake.

Additionally, the intent is that voting weight will be adjusted
continuously based upon each participant’s relative return-on-decision
track record over time. Thus, the intent is not only to reward
individuals who make better intellectual contributions to the group
(thereby encouraging them to share their wisdom), but also to give
greater weight to the ideas of those who demonstrate over time that they
make better decisions on average. At the same time, the system will
continue to benefit from the ideas of the entire group. In other words,
the Vega Fund’s investment decisions do not depend on simple democratic
majority votes, which would leave investment decisions vulnerable to
fads and the crowd mentality. Instead, Vega can be thought of as
democracy with accountability, with an overlay of meritocracy which
benefits not just those who demonstrate good decision-making, but all
the participants, including those who just benefit passively from their
wiser co-participants’ decisions.

The Ethereum blockchain has no built-in mechanism for determining the
value of the Fund’s assets, so in order to track return-on-decision for
the active participants, the Fund requires a reliable outside data feed
which regularly updates the Fund’s valuation data. Vega intends to use
the Fund’s own participants as distributed oracles for this purpose,
using the concept of Schelling Points; oracles will receive incentive
rewards for reporting values to the Fund, while being exposed to
potential penalties in the event of any inaccurate valuation reporting
(as indicated by valuations which are outside a reasonable range around
the average values reported by all the oracles). \[See “SchellingCoin: A
Minimal-Trust Universal Data Feed”, Vitalik Buterin, March 28, 2014.\]

The incentive structure embodied in the Vega Fund contract encourages
participants: **(a)** to search actively for attractive investment
opportunities and to make those opportunities available to the Fund; **(b)**
to perform independent research and analysis which contributes to the
collective wisdom of the group, enabling the Fund to make wise
investment decisions which benefit all the participants jointly; and **(c)**
to collect, validate, and record valuation data so that the Fund can
accurately measure its overall performance and the return-on-decision
over time for each decision-action of each active participant, improving
the collective wisdom of the Fund over time through continuous
adjustment of voting weights to reflect proven investment performance of
individual participants.

In addition, the incentive structure discourages individual participants
from taking actions which are counterproductive to the group’s common
interests (such as creating unattractive investment proposals, casting
votes for which there is negative return-on-decision over time, and
reporting of Fund asset values inaccurately). Also, Vega intends to make
all incentive rules dynamic, with rates of incentive rewards and
penalties being adjustable through proposals made by Fund participants,
subject to approval by the group. Finally, it should be noted that the
initial coding may provide for various voting thresholds which are
permanent, so that certain incentive arrangements require greater
consensus before modification of rules can take place (for example, some
types of proposals may be approved based on only a weighted-majority,
while other types of proposals may require two-thirds or a higher rate
of approval).

### Vega Open - Expanding the Power of the Fund

\[placeholder section\]

### Resistance is Futile

In some ways, the Vega Fund resembles a traditional hedge fund, mutual
fund, or venture capital fund. However, the Vega Fund replaces the
centralized, exclusive, restricted and opaque model of the traditional
fund industry with an alternative investment model that is completely
reversed. The Vega Fund is a decentralized, open, and transparent
investment platform – available to anyone who has access to the
internet, anywhere, at any time. Additionally, the Vega Fund eliminates
the “manager risk” and the “counterparty risk” inherent in traditional
fund investing, because with the Vega Fund there is no centralized fund
manager, and there is no centralized custody of capital. With the Vega
Fund, the Fund “manager” is the collective mind of the participants,
acting through an open-source Ethereum contract, and the Fund’s capital
is held only on the public Ethereum blockchain.

There are other initiatives underway in the crypto space which, on first
pass, may seem similar to the Vega Fund because, like the Vega Fund,
they are focused on pooling capital for investment in crypto assets
(Blockchain Capital and Polychain Capital being two examples). However,
in Vega’s view, these other initiatives are conceptually misguided. They
seek to invest in an asset class which is fundamentally all about
decentralization, and yet they are themselves structured around
centralized control.

\[Note: Of course, Vega may also be considered in some ways to resemble
The DAO; however, the Vega Fund’s decision-making and incentive
structures are substantially different.\]

Vega believes that, over time, the hive mind of the Vega Fund will prove
superior as an allocator of capital when compared to any individual fund
manager or small group of investment professionals. In the Vega Fund, a
myriad of participants will be assimilated, each adding his or her own
distinctive knowledge and experience, and the contributions of the many
will be harnessed to serve the interests of the hive. Vega expects that
the Vega Fund will not only produce superior returns for participants,
but will also demonstrate the viability of Vega’s approach to
decentralized management, paving the way for the Vega system to be used
in other funds focused on different asset classes, as well as in various
additional applications beyond financial investing, potentially
disrupting centralized approaches to management in a variety of fields.

### Vega Tokens

Investors in the Vega Fund participate through ownership of one or more
Vega Fund Tokens (VFT). VFT represent proportional access to the
cryptocurrency assets held by the Fund itself. Issuance of Vega Fund
Tokens will first occur in a limited pre-sale, open only to the initial
developers and other parties directly involved in the creation of the
project. Following the pre-sale, tokens will then be available to any
investors through an initial token launch ("ITL"), which will be
announced in advance and which will open at a preset date and time.
Subsequently, Vega expects that, after the initial token launch, VFT
will be available on established cryptocurrency exchanges such as
ShapeShift, Poloniex, Kraken, etc., as well as on other secondary
markets.

All purchases of VFT in both the pre-sale and the initial token launch
will be made by transfer of Ethereum tokens (ETH) from each investor
directly to the autonomous Vega Token Ethereum Contract (the
“Contract”), the same contract which will then issue all VFT.

100% of the capital paid into the Vega Token Contract will be committed to the Fund.
No capital paid into the Contract during the pre-sale or the initial
token sale will be paid out to any developer or promoter in connection
with the capital raise. This means initial developers intend to be
purchasers of tokens from the Contract, just like other investors who
purchase tokens in the initial token launch.

# Applications

### Information Marketplace
-  **An individual sells information to Vega and in return receives Vega tokens:**
A good way to understand a powerful use of Vega is to make a comparison to the relationship of user-driven news feeds like Twitter and Reddit to centralized news agencies like CNN. Today news corporations look to Twitter and Reddit to get the news, but it was not long ago where people needed specialists to find the news because there was no way to distribute information quickly on a large scale. In the same way, news agencies have been disrupted by frameworks like Twitter, centralized hedge funds will no longer be able to maintain their edge on market information if a system creates a way for anyone in the world to provide market information in exchange for a reward. 

### Decision Marketplace
- **Traders work for Vega:**
A trader no longer needs to raise their own capital to recognize the value of their expertise in decisions. By participating in Vega they are able to capitalize on the value of his or her decisions.
- **Companies form just for the purpose of voting on Vega:**
A company could form to solely focus on earning revenue by voting on Vega. In the same way, companies have formed around the practice of mining.

### Diversification Mechanism
- **Someone looking for exposure to a diversified class of on-chain assets purchases Vega tokens:**
An individual that is seeking exposure to a broad array of on-chain assets on Ethereum could participate in Vega instead of a centralized fund. Vega will provide the individual exposure at a cheaper cost both in terms of risk and fees.

### Subscription Service
- **A fund decides to hire Vega to manage 50% of their fund:**
A fund manager decides to place a "Request" offer to Vega which would give Vega the right to manage 50% of the fund's assets in exchange for a 5% performance fee paid to Vega for the management services performed.

### General DAO management

### An Autonomous CEO
- **A company decides to run their own instance of Vega as a way to make decisions about what to do within their organization:**
A group of co-workers at a company decide that their CEOs decisions could be better made if they were able to derive knowledge and input from everyone within their company. These workers set up their own local internal Ethereum network, and deploy Vega contracts on the network. They establish a metric by creating a metric offer to say "We are going to reward people that make decisions that benefit the company in terms of how productive a proposal causes the company to be." "Productivity" is measured from 0 being unproductive to 10 being very productive. Now that every co-worker knows what the desired goal is they can start to allocate tokens to what they believe are productive and unproductive decisions. At the end of say a year each co-worker is forced to report on the "Productivity" of each executed proposal. If they are within the same range of what others report they are eligible for token rewards, if they are outside of that range they will not be able to receive token rewards. Once those calculations are made, Vega figures out the value of each co-workers decisions in terms of productivity. The company decides that at the end of the year as an incentive for participating in the decision making process Vega tokens would be exchangeable for an extra bonus. It turned out that productivity increased so much during the year they leveraged Vega as their autonomous CEO, that the company decided through Vega to let the CEO look for another company to lead.

# Conclusion
_A system that enables participants to act in an individual capacity when harnessed as a collective is able to completely disrupt the existing hierarchical structures of management._

Vega was originally conceived as a kind of public utility that allows people from all over the globe to participate and express ownership in a completely decentralized organization that lives only on the internet itself. What is most interesting about Vega is that the organization has no centralized authority and single point of failure. In a sense, you can think of Vega as this group that exists both nowhere and everywhere. It is the idea that an organization can be invisible in terms of its physical appearance, however actually manifests itself in every societal structure and region of the population connected to the internet.