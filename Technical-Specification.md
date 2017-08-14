# Vega Technical Specification

Vega software executes all group actions through a democratic process, which essentially breaks down into three consecutively processed elements:

1. **Proposals and Votes:** Every action in Vega begins with the creation of a proposal by a user, specifying the details of the intended action and posting a deposit. Proposals are then voted on by other users through staking Vega tokens.

2. **Information Requests:** Following the expiration of a proposal Vega issues a request every so often for data metrics on a proposal. This data is used to attach values to proposals and determine their performance.

3. **Continuous Decision Rewards:** After Vega determines the value of a given proposal, active participants that voted on the proposal are either paid in new Vega Tokens or lose a portion of their existing ones depending on the value of their decisions.

In addition, Vega proposals may be used for internal governance issues, for example changing reward amounts or proposal expiration times. Internal governance (or "Structural") proposals are strictly for setting change within Vega software, and are not subject to information reporting or decision rewards.

The following section provides an in-depth technical overview of each of these elements.

-   [Vega Tokens](#vega-tokens)
-   [Proposals and Votes](#proposals-and-votes)
-   [Information Requests](#information-requests)
-   [Continuous Decision Rewards](#continuous-decision-rewards)
-	[Internal Governance](#internal-governance)

## Vega Tokens

The core of decision-making in Vega software is based on Vega smart-contract issued tokens. Tokens are essentially a representative of proportional voting power, as a percentage of the total amount of tokens in existence. Tokens are to be issued initally at smart-contract launch in a fixed amount, in any sort of distribution method. Following this, tokens will be continuously created and destroyed at a controllable rate as part of the Decision Rewards process.

Concerning the Ethereum implementation of Vega, tokens will follow the ERC-20 standard. Vega will use the MiniMe token provided by Giveth in order to ensure elements of upgradeability and a way to query historical account balances. We anticipate that Vega tokens for other blockchains will be developed along a similar standard.

## Proposals and Votes

### Proposals

Proposals are the general method through which every democratic decision in the Vega system occurs. Different types of proposals require different parameters upon creation, in addition to a name, description, and duration. 

| Field       | Description                                                                                                               | Data Type |
|-------------|---------------------------------------------------------------------------------------------------------------------------|-----------|
| Name        | A way to identify the title of the offer.                                                                                 | `bytes32` |
| Description | Any string, and or an IPFS path, URL, etc.                                                                                | `string`  |
| Duration    | Time the offer will be available for. Must be a minimum of 7 days, and a maximum of 30 days (calculated in block numbers) | `uint`  |

### Proposal Types

Financial proposals are used to drive financial actions within Vega.
They are intended to be simple and only impose a few types of data
input. The reason for the simplicity of these proposals is the ability
to generalize the framework so that more complex decisions can be made
with other contracts. Generalization of these proposals is important.
For example, an "Allocation" proposal could actually send tokens to an
options contract, exchange contract, or token launch contract.

**Allocation** Allocation proposals send assets (tokens) held
by Vega to another contract or address. This contract could be a token
sale, prediction market, exchange, or lending contract for example.

| Field    | Description                                                         | Data Type |
|----------|---------------------------------------------------------------------|-----------|
| Contract | The contract the tokens will be sent to.                            | `address` |
| Token    | The token used in the transaction. If not defined default to Ether. | `address` |
| Amount   | The number of tokens to send.                                       | `uint`    |

**Request** Request proposals are used to allow other contracts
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

**Structural** Structural proposals are used to redefine and improve the structure of
the Vega. These proposals are used to make decisions regarding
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

| Value | Description | Initial Value |
|-------------|----------------|-----------|
| Vega Cycle | Length in blocks of one Vega cycle |  64,800 (1/2 month) |
| Reporting Length | Amount of Vega cycles  |  1 Vega period  |
| Required Exposure | Rewards |  6 Vega period  |
| Token Mint | As a percentage of total voter deposits |  0.1 (10%)  |
| Proposal deposit | Amount of tokens needed to create a proposal of any type |  5 Vega tokens  |

[Do we need these ones?]
| Finders fee | ??? |  5 Vega tokens  |
| Initial metric | Metric |  5 Vega tokens  |
| Initial quorum | Percentage of total voter deposits to meet quorum |  20% of total current deposits  |


**Rewards proposal** Rewards proposals are used to establish rules
around incentive rewards.

| Field                   | Description                                                                       | Data Type |
|-------------------------|-----------------------------------------------------------------------------------|-----------|
| Event                   | Sets when and how often decision reward events take place based on a block count. | `uint`    |
| Reporting               | Sets the total available fee for all reporters during an event.                   | `uint`    |
| Vesting Period | Set's the number (or part) of years voters should be exposed to the upside and downside of their decisions within a individual proposal.  | `uint`    |
| Time | How many blocks in a year. This is a Vega year. Because blockchain block times change over time, this needs to be dynamic.  | `uint`    |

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

Initially, structural proposals will have pre defined values. Those values can be seen in the table below:


### Proposal States

Upon creation, proposals progress through several sequential states:

1. Voting:

2. Reporting:

3. Completion: 


## Information Requests

Vega must have some way to report the value of the proposals in terms of its metric. In the future many blockchains will have decentralized exchanges which could allow pricing information to be on-chain, however, in the short term, Vega will need to use an oracle to receive information regarding the value of proposals. Because the core Vega product is not in the business of providing oracle services the development team believes it would be best to leverage an existing oracle service both centralized and decentralized. In the event that Vega is not able to obtain information from a third party application such as Augur or Oraclize, or if there is some kind of dispute in the accuracy of the information Vega will default to its own decentralized oracle system that leverages focal points to establish a consensus around outside information.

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


## Continuous Decision Rewards 

Active participants are rewarded through the process of "Continuous Decision Rewards." Continuous Decision Rewards allow Vega to create a democratic voting structure that holds participants accountable for decisions made over time. The accountability of participants will create a decision model that will tend to perform better than group deliberations, opinion polls, and expert prognostications because the presence of monetary risk and reward provides a great motivation for voters to become informed about their decisions. You can think of voting in Vega as similar to betting: you are forced to take risks and either earn rewards or suffer from penalties based on the outcome of the event. In essence, it's an incentive structure to promote greater performance of the fund and create opportunity for individual profit.

The following diagram illustrates the simple mechanism through which Continuous Decision Rewards are determined. Market "Gain" is the potential or actual profitability of a proposal within the fund over a given period of time, **regardless of whether the proposal was executed or not**. A "yes" vote for a proposal resulting in
a Gain or a "no" vote for a proposal resulting in a loss yields a positive reward. A "no" vote for a proposal resulting in a Gain or a "yes" vote for a proposal resulting in a loss results in a penalty (realized risk).


[![Offer_Tree](https://image.ibb.co/h8TvqF/Reward_Tree.png)]()


### Voting Process

**1. Deposit** First, a participant deposits tokens into a voting contract. `deposit(uint _tokens)`

**2. Vote** Once tokens are deposited, a participant may vote in favor or against any pending proposal by proving the Id of the proposal, a number of tokens to allocate, and the position of support. If a participant votes in support of a proposal there voting record is referred to as a `toApprove` voter. If a participant votes against a proposal their vote is referred to as a `toDeny` vote. There is no third option to explicitly vote to abstain.

`vote(uint _offerId, uint _tokens, bool _support, bytes32 _hash)`

`if(_support == true): return toApprove; else if (_support == false): return toDeny;`

**3. Withdrawal** A participant may withdrawal tokens from the voting contract (*if allowed), which makes the tokens able to perform ERC-20 standard functions.
`withdrawal(address _who, uint _tokens)`

Vega tokens can exist in three states: _passive, _deposited, and staked_. A Vega Token in a Passive state allows access to all the functionality of an ERC-20 token. A Vega Token in a Deposited state is exposed to voting risk and is no longer transferable. When a token is in the Staked state it cannot be used for voting and cannot be transferred. A token is only in a Staked state when a participant casts a vote on a proposal, and the proposal is still in a Pending state. 

### Token States

- Passive: ERC-20 MiniMe functionality

- Deposited: not transferable, voting functionality

- Staked: not transferable, no voting functionality, staked for the duration a proposal is in the Pending state. (used for cumulative voting)

The design choice behind forcing token holders to deposit tokens in order to vote exists so voters, while subject to the possibility of rewards, are also exposed to the risk of penalties based on the performance of their decisions. This design follows the same idea of the Casper implementation of Proof-of-Stake; it is important for a system to have the ability to penalize bad behavior. 

Deposited tokens may be staked which exposes a participant to risk equal to the number of tokens staked on that proposal at the time it is passed by the required quorum. If a proposal does not reach quorum or is in some other way not passed, then the only individual whose risk is realized is the proposals creator.

A participant can simultaneously, with the creator, have the benefit of only being exposed to the participant's initial deposits risk during the voting period. As long as the participant's proposal passes, that participant is rewarded and no longer exposed to risk. This technique allows a confident participant to prevent duplicate proposals.

Vega uses a cumulative voting procedure. There are two important aspects of implementing a cumulative voting procedure: it forces voters to allocate their tokens proportionally and provides benefits for minority token holders through the reduction of voting power of any single token holder. When an actor stakes a token they are no longer able to use that token until the reporting period of that proposal is over, this is critical in that actors will vote for proposals and proposal positions they can achieve the highest expected value for every token they stake. This is an alternative to normal weight based voting schemes where the proposal at the end of its pending period looks at each of the voters and checks how many tokens they hold. This allows users to carelessly vote because each time they vote their weight remains the same. Cumulative voting through token stake voting removes these issues in normal weight based voting.

The following section will describe how Continuous Decision Rewards are calculated. 

### CDR Formulas

- Current Value = C<sub>v</sub>

- Starting Value = S<sub>v</sub>

**1.** Return On Decision = ROD = S<sub>v</sub> - S<sub>v</sub>

**2.** Compound Annual Growth Rate = CAGR = ROD<sup>(1 / `VegaPeriods`)</sup> - 1

Compound Annual Growth Rate - "CAGR" is metric that reflects the decisions performance over time. While ROD is a good measurement for decision performance, it does not take into account the cost of time.

**3.** Stake = the number of tokens moved from a Deposit state to a Staked state
 
  +stake = `toApprove`

  -stake = `toDeny`

The "stake" refers to how many tokens an actor used to vote for a specific proposal. If the stake is a positive number that means that the actor is staking tokens for the `toApprove` proposal position. If the stake is a negative number the actor is using the tokens to vote for the `toDeny` proposal position. Technically you do not make staking tokens negative, however for the purposes of demonstrating the CDR algorithm

**4.** Reward = stake * CAGR

The "Reward" is the number of tokens a given address will receive or lose after a reporting period. A Reward is not the number of tokens that a deposit account could gain or lose, it is rather a measurement of performance over time. 

**5.** Tokens = (Reward / |Total Rewards|) * Token Conversion

In order to get the current Deposit balance of a given account, the system divides the Reward of a single voter by the absolute value of the total Rewards for all current voters in the system and then multiplies that number by the Token Conversion number provided in a Rewards proposal.


The following section will highlight how CDR works through a few examples.

### CDR Examples

We need to first establish some base variables that describe the current state:

Total Token Supply = 12,000,000

Total Deposit Balances = 1,200,000

Average Account Deposit Balance = 3,000
* There are ~400 accounts deposited.

Token Conversion = 120,000 = 10% of Total Deposit Balances

|Total Rewards| = 175,000

**Example A: Voter votes in support and proposal has positive CAGR**
- Stake +100 = `toApprove(100)`
- Proposal CAGR = +50%
- Tokens = 34 = ((+100 * +50%) / 175,000) * 120,000

**Example B: Voter votes not in support and proposal has negative CAGR**
- Stake -100 = `toDeny(100)`
- Proposal CAGR = -50%
- Tokens = 34 = ((-100 * -50%) / 175,000) * 120,000

**Example C: Voter votes in support and proposal has negative CAGR**
- Stake +100 = `toApprove(100)`
- Proposal CAGR = +50%
- Tokens = -34 = ((100 * -50%) / 175,000) * 120,000

**Example D: Voter votes not in support and proposal has positive CAGR**
- Stake -100 = `toDeny(100)`
- Proposal CAGR = -50%
- Tokens = -34 = ((-100 * +50%) / 175,000) * 120,000


### Game Theory Behind CDR

- The group in total makes negative decisions, but I make positive ones.

- The group in total makes positive decisions, but I make negative ones.

- If the group makes good decisions passive holders pay in dilution. If the group makes bad decisions the depositors pay the passive holders in equity.


- If you take into account time, those who make good decisions suffer from time, and those who make bad decisions gain from time.


- As CAGR approaches zero over time, I will receive some of my lost tokens back.

   - cost of time

- As CAGR approaches zero over time, I will lose some of my token gains.
   
   - cost of time

## Internal Governance

[description of structural proposals]