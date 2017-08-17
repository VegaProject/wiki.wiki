# Vega Technical Specification

The main functionality of Vega is driven by financial action, in which Vega software facilitates democracy and monitors user performance. Vega's method for processing financial action can be broken down into three distinct elements: 

1. **Proposals and Votes:** Every action in Vega begins with the creation of a proposal by a user, specifying the details of the intended action and posting a deposit. Proposals are then voted on by other users through staking Vega tokens.

2. **Information Requests:** Following the democratic decision on a proposal, Vega issues a request every so often for data metrics on a proposal. This data is used to attach values to proposals and determine their performance.

3. **Continuous Decision Rewards:** Comparing the measured performance of proposals to user decisions, Vega rewards or penalizes voters in Vega Tokens by adding or subtracting from their initial deposits.

Additionally, Vega contains separate proposals for internal governance. This feature is added under the assumption that Vega implementations must have the ability to adapt to external change.

The following section provides an in-depth technical overview of each of these elements.

-   [Vega Tokens](#vega-tokens)
-   [Proposals and Votes](#proposals-and-votes)
-   [Information Requests](#information-requests)
-   [Continuous Decision Rewards](#continuous-decision-rewards)

## Vega Tokens

At the core of every action in Vega software is an exchange of Vega smart-contract issued tokens. Tokens are cryptocurrency assets directly representative of proportional voting power in Vega, as a percentage of the total amount of tokens in existence. Creation of tokens begins with initial mass issuance during smart-contract launch, at a fixed amount and in any sort of distribution method. Following this, tokens used in voting will be both created as rewards and destroyed as penalties at a controllable rate as part of the Continuous Decision Rewards process.

Concerning the Ethereum implementation of Vega, tokens will follow the ERC-20 standard. Vega will use the MiniMe token provided by Giveth in order to ensure elements of upgradeability and a way to query historical account balances. We anticipate that Vega tokens for other blockchains will be follow a similar standard.

## Proposals and Votes

### Proposals

Proposals are the general method through which every democratic decision in the Vega system occurs. Proposals are not subject to review by any central authority, meaning they are exclusively decided on by Vega token holders. 

Various types of proposals are outlined in this section, each of which require specific parameters. However all proposals share these three common parameters:

| Field       | Description                                                                                                               | Data Type |
|-------------|---------------------------------------------------------------------------------------------------------------------------|-----------|
| Name        | A way to identify the title of the offer.                                                                                 | `bytes32` |
| Description | Any string, and or an IPFS path, URL, etc.                                                                                | `string`  |
| Duration    | Time the offer will be available for. Must be a minimum of 7 days, and a maximum of 30 days (calculated in block numbers) | `uint`  |

Any user is able to create proposals, as long as they are able to post the required Vega token deposit (initially set at 5 tokens). Proposal deposits are implemented in order to reduce proposal spam, and may be adjusted in value by vote. Vega treats proposal deposits as a "yes" vote subject to the same rewards system as all other votes.

#### Creating Proposals

A user can create a proposal through the following process
	1. [technical how-to create proposal, as in how a function might look]

### Financial Action

The main types of Vega proposals regard financial action on contract-held assets. Financial proposals are general in their implementation, simply requiring the following additional parameters:

| Field    | Description                                                         | Data Type |
|----------|---------------------------------------------------------------------|-----------|
| Contract | The contract the tokens will be sent to.                            | `address` |
| Token    | The token used in the transaction. If not defined default to Ether. | `address` |
| Amount   | The number of tokens to send.                                       | `uint`    |
| Request  | Is the proposal a request? (used for categorization)				 | `bool`	 |

The destination contract, independent from Vega, defines the exact method in which sent tokens are used. This could be any sort of financial action, for example an options contract, exchange contract, ICO contract, etc. Vega itself is only concerned tracking performance of the tokens received in the exchange. This creates room for unlimited flexibility, however voters must take responsibility for verfying the security of destination contracts. 

For clarity, finacial proposals are categorized into two types as specified by the "Request" parameter:

**Allocation Proposals** This type is a proposal that allocates Vega-held tokens to a contract in any sort of exchange. Allocations should be the most common proposal as they encompass most types of financial action.

**Request** While technically operating in the same manner as an allocation, this type differs in that it requests rights to manage tokens on behalf of another entity. Presumably, the destination contract gives Vega [merge with allocation and define in vega open?] 

### Internal Governance

Structural proposals are used to redefine and improve the structure of the Vega. Structural proposals follow the same voting process as financial proposals, however are not subject to information reporting or decision rewards. These proposals are used to make decisions regarding topics such as internal governance mechanisms, voting quorums, fees, inflation, metrics, etc.

| Value | Required Value | Initial Value |
|-------------|----------------|-----------|
| Vega Cycle | Length in blocks of one Vega cycle |  `64800` (1/2 month) |
| Reporting Length | Amount of Vega cycles  |  `1` (1/2 month) |
| Required Exposure | Amount of Vega cycles |  `6` (3 months) |
| Token Mint | Percentage of total existing tokens  |  `0.1` (10%)  |
| Proposal Deposit | Amount of Vega tokens |  `5`  |
| Change Quorum | Percentage of total voter deposits |  `0.2` (20%)  |
| Static Quorum | Should the quorum auto-adjust? | `false` |

[Do we need these ones?]
| Finders fee | ??? |  5 Vega tokens  |
| Initial metric | Metric |  5 Vega tokens  |

[Liquidation proposal, different quorum]

### Voting Process

Voting on proposals begins immediately after proposal creation and ends after the specified duration. Following expiration, votes are tallied as "yes" and "no" totals. In order to pass, total "yes" votes must exceed total "no" votes, and a quorum of participation overall must be met (initially 20% of all Vega tokens). Successful proposals are executed by the Vega contract. Regardless of results votes are logged and linked to deposits in order to determine rewards in a later step.

#### Variable Quorum

Given the difficultly in predicting participation levels the quorum must be able to adjust automatically over time. The following formula outlines how Vega adjusts the quorum each cycle:

	```
	new quorum = 0.2q + 0.8n 

	where
	q = current quorum
	n = average of proposal participation in last Vega cycle
	```

The quorum calculation ignores proposals with less than 5% participation in `n` to prevent influence by extremely low participation proposals. Additionally, this sets a minimum possible quorum at 5% which is unlikely to be reached. Voters have the option to disable this feature and set a _Static Quorum_ through a structural proposal.

[this next part will be integrated into token states]

**3. Withdrawal** A participant may withdrawal tokens from the voting contract (*if allowed), which makes the tokens able to perform ERC-20 standard functions.
`withdraw(address _who, uint _tokens)`

Vega tokens can exist in three states: _passive_, _deposited_, and _staked_. A Vega Token in a Passive state allows access to all the functionality of an ERC-20 token. A Vega Token in a Deposited state is exposed to voting risk and is no longer transferable. When a token is in the Staked state it cannot be used for voting and cannot be transferred. A token is only in a Staked state when a participant casts a vote on a proposal, and the proposal is still in a Pending state. 

#### Token States

- Passive: ERC-20 MiniMe functionality

- Deposited: not transferable, voting functionality

- Staked: not transferable, no voting functionality, staked for the duration a proposal is in the Pending state. (used for cumulative voting)

The design choice behind forcing token holders to deposit tokens in order to vote exists so voters, while subject to the possibility of rewards, are also exposed to the risk of penalties based on the performance of their decisions. This design follows the same idea of the Casper implementation of Proof-of-Stake; it is important for a system to have the ability to penalize bad behavior. 

Deposited tokens may be staked which exposes a participant to risk equal to the number of tokens staked on that proposal at the time it is passed by the required quorum. If a proposal does not reach quorum or is in some other way not passed, then the only individual whose risk is realized is the proposals creator.

A participant can simultaneously, with the creator, have the benefit of only being exposed to the participant's initial deposits risk during the voting period. As long as the participant's proposal passes, that participant is rewarded and no longer exposed to risk. This technique allows a confident participant to prevent duplicate proposals.

Vega uses a cumulative voting procedure. There are two important aspects of implementing a cumulative voting procedure: it forces voters to allocate their tokens proportionally and provides benefits for minority token holders through the reduction of voting power of any single token holder. When an actor stakes a token they are no longer able to use that token until the reporting period of that proposal is over, this is critical in that actors will vote for proposals and proposal positions they can achieve the highest expected value for every token they stake. This is an alternative to normal weight based voting schemes where the proposal at the end of its pending period looks at each of the voters and checks how many tokens they hold. This allows users to carelessly vote because each time they vote their weight remains the same. Cumulative voting through token stake voting removes these issues in normal weight based voting.

#### User Voting

Any holder of any amount of Vega tokens is eligible to vote on all proposals. Voting on a proposal follows a fairly simple process:

	1. Vega tokens must first be deposited into the Vega contract through `deposit(uinit _tokens)`.

	2. Deposited tokens are eligible for staking as a proportionally weighted "yes" or "no" vote on active proposals. Through `vote(uint _offerId, uint _tokens, bool _support, bytes32 _hash)` users specify the ID of the offer, an amount of deposited tokens to stake, their position, and ? hash.

	3. Staked tokens are held for a minimum _Required Exposure_ period (initially 3 months), in which they are exposed to Continous Decision Rewards and are unusable in further voting.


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


