# Vega Technical Specification

Table of Contents
-----------------
-   [Continuous Decision Rewards](#continuous-decision-rewards)
-   [Shelling Points](#shelling-points)
-   [Proposals](#proposals---decision-making-framework)
-   [Tokens](#tokens)


## Continuous Decision Rewards

Active participants are rewarded through the process of "Continuous
Decision Rewards." Continuous Decision Rewards allow Vega to create a democratic
voting structure that holds participants accountable for decisions made
over time. The accountability of participants will create a decision model that will tend to perform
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
"yes" vote for one resulting in a loss results in a penalty (realized risk).


[![Offer_Tree](https://image.ibb.co/h8TvqF/Reward_Tree.png)]()


### Voting Process

**1. Deposit** First, a participant deposits tokens into a voting
contract. `deposit(uint _tokens)`

**2. Vote** Once tokens are deposited, a participant may vote in favor or against any pending offer by proving the Id of the offer, the amount of
tokens to allocate, the position of support and a hash used to make the
voting blind.
`vote(uint _offerId, uint _tokens, bool _support, bytes32 _hash)`

**3. Withdrawal** A participant may withdrawal tokens from the voting contract (*if allowed), which makes the tokens able to perform ERC20 standard functions.
`withdrawal(address _who, uint _tokens)`

Vega tokens can exist in 1 of 3 states: passive, deposited, or staked. a Vega Token in a Passive state allows access to all the functionality of a ERC-20 coin. a Vega Token in a Deposited state is exposed to risk and cannot leverage all of the functionality of a ERC-20 coin. At any given time, a participant will only be exposed to a total token risk equal to the deposited tokens. 

The design choice behind forcing token holders to deposit tokens in order to vote exists so voters, while subject to the possibility of rewards, are also exposed to the risk of penalties based on the performance of their decisions. This design follows the same idea of the Casper implementation of Proof Of Stake; it is important for a system to have the ability to penalize bad behavior. We do, however, penalize unsuccessful information in an initially static way and reward successful information dynamically. A participant cannot withdraw tokens such that the participant's deposited tokens go below the participant's total exposed risk. 

Deposited tokens may be staked which exposes a participant to risk equal to the number of tokens staked on that proposal at the time it is passed by quorum. If a proposal does not reach quorum or is in some other way not passed, then the only individual whose risk is realized is the proposals creator.

A participant can simultaneously, with the creator, have the benefit of only being exposed to the participant's initial deposits risk during the voting period. As long as the participant's proposal passes, that participant is rewarded and no longer exposed to risk. This technique allows a confident participant to prevent duplicate proposals.

Vega uses a cumulative voting procedure. There are two important aspects of implementing a cumulative voting procedure: it forces voters to allocate their tokens proportionally, and provides benefits for minority token holders through the reduction of voting power of any single token holder. 

### Formulas

- voteMultiple = Vote Multiple

- approvedTokens = Approved Tokens

- deniedTokens = Denied Tokens

- totalTokens = Total Tokens = approvedTokens + deniedTokens

| Description                      | Formula                       |
|----------------------------------|-------------------------------|
| Vote Multiple of Approved Tokens | voteMultiple (of) approvedTokens = 1 ÷ approvedTokens ÷ totalTokens |
| Vote Multiple of Denied Tokens   | voteMultiple (of) deniedTokens = 1 ÷ deniedTokens ÷ totalTokens |

- currentValue = Current value of assets under proposal

- proposalCost = Total initial proposal cost

- proposalReturn = Proposal Return = currentValue - proposalCost

- returnOnDecision = Return On Decision (ROD) = (currentValue - proposalCost) ÷ proposalCost

- outcomePositive = dependent on state of returnOnDecision as follows

| Outcome State      | Outcome statement |                                                   
|--------------------|--------------------------------------------------------------|
| outcomePositive =  | `if (ROD > 0): return true;` |
| outcomePositive =  | `if (ROD < 0): return false;` |
| OutcomePositive =  | `if (ROD == 0): return undefined; else: return undefined` |

- tokensVoted = Tokens Voted

- tokenRewards = Token Rewards (can be positive or negative)

| Description                        | Formula                                           |
|------------------------------------|---------------------------------------------------|
| Token Rewards of "toApprove" voter | tokenRewards (toApprove) = tokensVoted * (voteMultiple * approvedTokens) * (returnOnDecision) |
| Token Rewards of "toDeny" voter    | tokenRewards (toDeny) = tokensVoted * (voteMultiple * deniedTokens) * (returnOnDecision) |

Every voting address contains a balance of Reward Tokens tracking and the amount of positive rewards. Token Rewards are a measurement of performance that calculates the amount of Vega Tokens a user will receive during a Rewards Event in a dynamic way. Token Rewards are not necessarily equal to amount of Vega Tokens a participant will receive. The following formulas illustrate how Reward Tokens are converted to Vega Tokens. Token Rewards are newly minted tokens that are minted at a rate determined through a vote which occurs at regular intervals. A given number of tokens are minted for each block and distributed in an amount that is proportional to an participants current share of Reward Tokens. 

- (address) = "of a given address"

- positiveTokenRewards = Positive Token Rewards = PT<sub>r</sub>

- negativeTokenRewards  = Negative Token Rewards = NT<sub>r</sub>

- Individual Payout (Reward) =  positiveTokenRewards (address) ÷ Σ PT<sub>r</sub> (address)

- Negative Payout Percentage = negativeTokenRewards (address) ÷ Σ NT<sub>r</sub> (address)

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

ROD = (15,000 - 3,500) / 3,500 =  3.285714286

Op = Outcome Positive = True

On = Outcome Negative = False

User A Tv = 5 = ToApprove

User B Tv = 5 = ToDeny

| Description                        | Formula                                                                 |
|------------------------------------|-------------------------------------------------------------------------|
| Token Rewards of "toApprove" voter | Tr (User A) = (5) * (1.093333334) * (3.285714286) = 18  |
| Token Rewards of "toDeny" voter    | Tr (User B) = (5) * (11.714285667)* (3.285714286) = 192 |
| Token Risks of "toApprove" voter   | risk = 5                                                |
| Token Risks of "ToDeny" voter      | risk = 5                                                |


Because the outcome was positive, the voters in the "ToApprove" group
will receive rewards, while the voters in the "ToDeny" group will
realize their risk. Therefore, using User A & B as the example, the
following would be what each user would receive in token rewards or realize in token risks:

User A Tr = +18

User B Tr = risk = 5

Note that risk is always directly linked to the number of tokens that a voter has staked on a decision, while token rewards are a dynamic value proportional to the "dilution" of the voter base in agreement with the decision. In other words, an actor should be rewarded more for being correct in the minority than being correct in the majority but when accounting for risk, this is not a factor.

Imagine that the same calculations are performed in a
scenario where there is a negative outcome of 11,500;
The following payout for User A & B are the following:

Cv = Current Value = 13,500

Pc = Proposal Cost = 25,000

Pr = Proposal Return = Cv - Pc = -11,500

ROD = |Pr| / Pc =  .46

Op = Outcome Positive = Pr > 0 =  False

On = Outcome Negative = Pr < 0 = True

User A Tv = 5 = ToApprove

User B Tv = 5 = ToDeny


| Description                        | Formula                                                                 |
|------------------------------------|-------------------------------------------------------------------------|
| Token Rewards of "ToApprove" voter | Tr (User A) = (5) * (1.093333334) * (.46) =  2.5146666682 |
| Token Rewards of "ToDeny" voter | Tr (User B) = (5) * (11.714285667)* (.46) = 26.9428570341|
| Token Risks of "toApprove" voter   | risk = 5                                                |
| Token Risks of "ToDeny" voter      | risk = 5                                                |

User A = -5 Tokens Risks

User B = +26.9428570341 Tokens Rewards

Note that while the rewards are heavily affected by the changes in the parameters for the proposal and the payout for the proposal the risk is still immediately tied to the actions of the voter. While the potential rewards of a decision have the ability to change based on the performance of the proposal an actor should always have an idea of exactly how much risk they're exposing themselves to which allows for actors to participate in the market without over exposure.


The duration of a reward event is directly tied to the number of tokens than can be "lost" from the `unsuccessful` voting population of a given proposal. Given the most basic of examples say we have a proposal that has a `ROD > 0`, therefore the `toApprove` voters would be considered `successful` and the `toDeny` voters would be considered `unsuccessful`. This means that when the total value of the `toDeny` voting tokens is less than or equal to the absolute value of the difference between the proposal cost and current value of the proposal the duration of the reward event has passed. A centralized entity will automatically trigger the evaluation function on the reward contract if an individual actor has not done so within ~1 hour of these conditions being met. Once this happens the `unsuccessful` voting population will lose all tokens staked on the given proposal and the `successful` population will realize their gains through the annual VT/block mint rate.
*PseudoCode*
```
If(outcomePositive)
    If (totalTokensNay) <= |currentValue - proposalCost|
        payoutYay = true
        CalculateRewards(payoutYay)
        return
Else If(outcomeNegative)
    If (totalTokensYay) <= |currentValue - proposalCost|
        payoutYay = false
        CalculateRewards(payoutYay)
        return
else()
    handle erroneous outcome
``` 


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


## Tokens

| Category | Monetary Policy |
| ------------- | ------------- |
| Total supply | Non-fixed |
| Standard | ERC-20 - ERC-223; Whatever becomes the standard at the time of launch. |
| Divisibility | 18 decimal points |
| Issuance methods | Finders Fees, Continuous Decision Rewards |
| Destruction methods | Proxy contracts |