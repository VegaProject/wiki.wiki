Vega Technical Specification
==================================================

Table of Contents
-----------------
-   [Continuous Decision Rewards](#continuous-decision-rewards)
-   [Shelling Points](#shelling-points)
-   [Proposals](#proposals---decision-making-framework)
-   [Tokens](#tokens)


Continuous Decision Rewards
---------------------------

Active participants are rewarded through the process of "Continuous
Decision Rewards." This is how Vega is able to create a democratic
voting structure that holds participants accountable for decisions made
over time. This creates a decision model that will tend to perform
better than group deliberations, opinion polls, and expert
prognostications, because the presence of monetary risk and reward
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

### CDR Formula

Vm = Vote Multiple

Ta = Approved Tokens

Td = Denied Tokens

Tt = Total Tokens = Ta + Td

| Description                      | Formula                       |
|----------------------------------|-------------------------------|
| Vote Multiple of Approved Tokens | Vm (Ta) = 1 ÷ \[(Ta) ÷ (Tt)\] |
| Vote Multiple of Denied Tokens   | Vm (Td) = 1 ÷ \[(Td) ÷ (Tt)\] |

Cv = Current Value

Pc = Proposal Cost

Pr = Proposal Return = Cv - Pc

ROD = Return On Decision = (Cv - Pc) ÷ Pc

Op = Outcome Positive

On = Outcome Negative

| Description | Formula                                                      |
|-------------|--------------------------------------------------------------|
| Get Op      | `if (ROD > 0): return true; if (ROD == 0): return undefined` |
| Get On      | `if (ROD < 0): return true; if (ROD == 0): return undefined` |

Tb = Token Balance

Tr = Token Rewards (can be positive or negative)

| Description                        | Formula                                           |
|------------------------------------|---------------------------------------------------|
| Token Rewards of "ToApprove" voter | Tr (ToApprove) = \[Tb\] \* \[Vm (Ta)\] \* \[ROD\] |
| Token Rewards of "ToDeny" voter    | Tr (ToDeny) = \[Tb\] \* \[Vm (Td)\] \* \[ROD\]    |

Payout of tokens = tokens paid to a voting address

New tokens minted = a number of tokens minted for a given rewards event.

Payout of tokens = New tokens minted \* Tr (address) ÷ Σ \[Tr
(address)\]

### Example of Continuous Decision Rewards

Ta = Approved Tokens = 75

Td = Denied Tokens = 7

Tt = Total Tokens = 75 + 7 = 82

| Description                      | Formula                               |
|----------------------------------|---------------------------------------|
| Vote Multiple of Approved Tokens | Vm (75) = 1 ÷ (75 ÷ 82) = 1.093333334 |
| Vote Multiple of Denied Tokens   | Vm (7) = 1 ÷ (7 ÷ 82) = 11.714285667  |

Cv = Current Value = 15,000

Pc = Proposal Cost = 3,500

Pr = Proposal Return = 15,000 - 3,500 = 11,500

ROD = (15,000 - 3,500) / 3,500 = 2.285714286 --- this is wrong and from here the example is bad.

Op = Outcome Positive = True

On = Outcome Negative = False

User A Tb = 5 = ToApprove

User B Tb = 5 = ToDeny

| Description                        | Formula                                                                 |
|------------------------------------|-------------------------------------------------------------------------|
| Token Rewards of "ToApprove" voter | Tr (User A) = \[5\] \* \[1.093333334\] \* \[2.285714286\] = 12.4952..   |
| Token Rewards of "ToDeny" voter    | Tr (User B) = \[5\] \* \[11.714285667\] \* \[2.285714286\] = 133.8776.. |

Because the outcome was positive, the voters in the "ToApprove" group
will receive rewards, while the voters in the "ToDeny" group will
receive penalties. Therefore using User A & B as the example, the
following would be what each user would receive in token rewards:

User A Tr = +12.4952

User B Tr = -5

While each user could have a greater balance than they used to vote
(i.e., they could have more than 5 voting tokens each), let's assume for
simplicity that each user used his or her total tokens to vote in this
example. We can now calculate how many tokens User A & B will have after
the fact at this current state in time:

User A = 12.4952 Tokens Rewards

User B = 0 Tokens Rewards

You could imagine that the same calculations were performed in a
scenario where there was a negative outcome of 11,500; in that scenario,
the following would be the payout for User A & B:

User A = 0 Tokens Rewards

User B = 133.8776 Tokens Rewards

Alternatively, if there was instead a positive return of 11,500, we can
then calculate how many tokens will be paid out if there was a total of
150,000 total token rewards issued among various voters, and if during
this reward event 600,000 tokens will be minted for the purpose of
issuing rewards. We would use the following calculation to find just how
many tokens User A would realize:

12.4952 / 150,000 = 0.000083301

0.000083301 \* 600,000 = 49.9808

49.9808 tokens would be given to User A

| Token Issuance Rate |
|---------------------|
| 3 VFT Per Block     |

Shelling Points
------------------------------------------------------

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

| Range                            |
|----------------------------------|
| 25th - 75th Percentile           |
| Value                            |
| Average of all reports in range. |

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

Proposals - Decision-Making Framework
-------------------------------------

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


Tokens
-------------------------------------

| Category | Monetary Policy |
| ------------- | ------------- |
| Total supply | Non-fixed |
| Standard | ERC-20 - ERC-223; Whatever becomes the standard at the time of launch. |
| Divisibility | 18 decimal points |
| Issuance methods | Creation and Credit offers, Finders Fees, Continuous Decision Rewards |
| Destruction methods | Proxy contracts |