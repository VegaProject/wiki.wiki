**This is my working document for the final release**

# Vega Fund

## Table of Contents
- [Introduction](#introduction)
- [A Decentralized Hedge Fund](#a-decentralized-hedge-fund)
	 - [Design Priorities](#design-priorities)
- [Technical Specification](#technical-specification)
	 - [Vega Tokens](#vega-tokens)
	 - [Proposals and Votes](#proposals-and-votes)
	 - [Information Requests](#information-requests)
	 - [Continuous Decision Returns](#continuous-decision-returns)
- [Softract.io](#softract\.io)
	 - [Vega Open](#vega-open)
	 - [Vega.Fund](#vega\.fund)
- [Conclusion](#conclusion)

## Introduction

The development and popularity of decentralized autonomous organizations ("DAOs") has proven the need for easily accessible and fair democratic systems. In a blockchain setting, DAOs are a promising tool for democratic financial management. However, the failures of past DAOs have led to stagnation in the development of new systems. We believe that the issues of the past result from three points of failure:

1. **Participation:** Lack of voter participation and failure to motivate voting in the best interest of the group, leading to stagnant systems;

2. **Accessibility:** Centralized key software elements, limiting the fair nature of systems;

3. **Inflexibility:** Lack of ability to change software strucuture, leading to systems that were unable to adapt for the future.

We consider all of these issues solveable with current technology, and seek to create a reinvented DAO system designed for the future of blockchain. [reword]

## A Decentralized Hedge Fund

Vega Fund ("Vega") is an effort to create an actively crowd-managed, autonomous, and decentralized fund focused exclusively in the crypto/blockchain asset class. Vega solves the failures of past DAOs by being more than a voting system, featuring:

1. Incentive structures designed to motivate voter participation that aligns with the shared interests of the group;

2. Proposal and voting mechanisms not subject to review by any central authority;

3. Internal governance mechanisms to allowing the software to adapt over time.

At its core, Vega is smart-contract software designed to run on existing blockchain systems. Initially, Vega will be developed for the Ethereum network, the largest smart-contract-supporting blockchain exisiting today. This first fund, VegaEthereum, will fully comprise of Ethereum network assets. Following the launch of other successful blockchains, Vega will be developed for such platforms. Currently, promising technologies EOS.IO and Tezos are the main candidates for Vega development, as VegaEOS and VegaTezos respectively.

### Design Priorities

[feature description]

## Technical Specification

Functionality in Vega is driven by financial action, where Vega software facilitates democracy and monitors user performance. Vega's method for processing action can be broken down into three distinct elements: 

1. **Proposals and Votes:** Every action in Vega begins with the creation of a proposal by a user, specifying the details of the intended action and posting a deposit. Proposals are then voted on by other users through staking Vega tokens.

2. **Information Requests:** Following the democratic decision on a proposal, Vega issues a request every so often for data metrics on a proposal. This data is used to attach values to proposals and determine their performance.

3. **Continuous Decision Returns:** To encourage greater particpation and smarter voting, Vega rewards or penalizes voters in Vega Tokens based on tracked performance.

Additionally, Vega contains separate proposals for internal governance. This feature is added under the assumption that Vega implementations must have the ability to adapt to external change.

The following section provides an in-depth technical overview of each of these elements.

## Vega Tokens

At the core of every action in Vega software is an exchange of Vega smart-contract issued tokens. Tokens are cryptocurrency assets directly representat proportional voting power in Vega, as a percentage of the total amount of tokens in existence. Creation of tokens begins with initial mass issuance during smart-contract launch, at a fixed amount and in any sort of distribution method. Following this, tokens used in voting will be both created as rewards and destroyed as penalties at a controllable rate as part of the Continuous Decision Returns process.

Concerning the Ethereum implementation of Vega, tokens will follow the ERC-20 standard. Vega will use the MiniMe token provided by Giveth in order to ensure elements of upgradeability and a way to query historical account balances. We anticipate that Vega tokens for other blockchains will be follow a similar standard.

## Proposals and Votes

### Proposals

Proposals are the general method through which every democratic decision in the Vega system occurs. Proposals are created and voted upon by token holders, meaning they are never subject to review by a central authority. 

Both types of proposals are outlined in this section require specific parameters. Creation of both types of proposals begins with specifying a name and description using:

	[createProposal or createIssue](
		bytes32 _name, 
		string _description, 
		unit _duration, 
		...)

Additionally, the `_duration` in days must be specified to set how long voting lasts. This value is limited between a range of 7 to 30 days.

Any user is able to create proposals using this method as long as they are able to post the required Vega token deposit (initially set at 5 tokens). Proposal deposits are intended to reduce proposal spam, and may be adjusted in value by voters. Vega treats proposal deposits as a "yes" vote from the creator, subject to the same Continuous Decision Returns system as all other votes.

#### Financial Action

Most types of of Vega proposals will regard financial action on contract-held assets. _Financial Proposals_ fulfill this role in a generalized fashion. Creating one can be done using:

	createProposal(bytes32 _name, string _description, _unit duration, 
		address _contract,
		uint _amount,
		[address _token]
		)

The destination `_contract` (independent from Vega) defines the exact method in which sent tokens are used. The generalized element of financial proposals comes from this parameter, which can be used for any type of financial action. For example, the address could reference an options contract, exchange contract, ICO contract, etc. Therefore Vega itself is only concerned tracking performance of the tokens received in the exchange. This creates room for unlimited flexibility, however voters must take responsibility for verfying the security of destination contracts. 

An `_amount`, along with the optional `_token` parameter specify how much of what type of asset to send to the destination contract. Not specifying a token defaults to using the blockchain's base token (ex. Ether, Tez).

Financial proposals will be immediately executed upon passing a vote, however if an error occurs in interacting with the contract no action will occur and Continuous Decision Returns will not be calculated.

#### Internal Governance

_Structural Proposals_ are used to redefine and improve the structure of the Vega for continued future use. Creating one is done with:

	createIssue(bytes32 _name, string _description, _unit duration, 
		unit _type,
		[datatype] _value
		)

The `_type` references the software element to adjust, followed by what `_value` it should be set to. The list of all possible structural changes is provided below:

| `_type` | Change | Required Input | Initial Value |
|---|---|---| --- |
| 0 | Vega Cycle | Length in blocks of one Vega cycle |  `64800` (1/2 month) |
| 1 | Reporting Length | Amount of Vega cycles  |  `1` (1/2 month) |
| 2 | Required Exposure | Amount of Vega cycles |  `6` (3 months) |
| 3 | Token Mint | Percentage of total existing tokens  |  `0.1` (10%)  |
| 4 | Proposal Deposit | Amount of Vega tokens |  `5`  |
| 5 | Change Quorum | Percentage of total voter deposits |  `0.2` (20%)  |
| 6 | Static Quorum | Should the quorum auto-adjust? | `false` |
| 7 | Metric | ? | ? |

Structural proposals follow the same voting process as financial proposals, however are not subject to Continous Decision Returns. Successful structural propsals are effective immediately upon passing a vote, and are disregarded if failed. 

### Voting Process

Voting begins immediately after proposal creation and ends after the specified period (between 7 - 30 days). After ending, votes are tallied as "yes" and "no" totals. In order to pass, total "yes" votes must exceed total "no" votes, and a quorum of voter participation overall must be met (initially 20% of existing Vega tokens).

#### Variable Quorum

Given the difficultly in predicting participation levels, the quorum must be able to adjust automatically over time. The following formula outlines how Vega adjusts the quorum each cycle:

	New Quorum = 0.2Q + 0.8N 

	Q = current quorum
	N = average proposal participation in last Vega cycle (initially 1/2 month)

The quorum calculation ignores proposals with less than 5% participation when finding `N` to prevent influence by extremely low participation proposals. Additionally, this sets a minimum possible quorum at 5% which would be unlikely to be reached. Voters have the option to disable this feature using the _Static Quorum_ structural proposal.

#### Token States

For clarity regarding their use in voting, tokens can be deemed to "exist" in three states: _passive_, _deposited_, and _staked_.

- **Passive** tokens are all tokens held outside the Vega contract.

Any token holder not participating in voting will have _passive_ tokens, which are transferable and usable like any other ERC-20 token. Any user holding any amount of _passive_ tokens is eligible to vote on proposals. In order to vote tokens must first be deposited into the Vega contract address using:

	deposit(uint _tokens)

By specifying the amount of tokens to deposit (note that an address may own tokens in every state simultaneously).

- **Deposited** tokens are held by the Vega contract but linked to their depositor. These tokens are only eligible for use in voting.

To take deposited tokens out of the Vega contract, which can occur at any time, depositors can use:

	withdraw(address _recipient, uint _tokens)

To vote on a proposal, depositors can use:

	vote(uint _offerId, uint _tokens, bool _support, bytes32 _hash)

Where they must specify the ID of the offer, an amount of deposited tokens to stake, their position, and [whats this hash?].

- **Staked** tokens are held by the Vega contract and are locked into a vote. This is the only state in which tokens may be created or destroyed.

Tokens staked in a proposal are not eligible for withdrawal until after the minimum Required Exposure period (initially 3 months), in which they are exposed to Continous Decision Rewards and are unusable in further voting. Following this risk exposure period, staked tokens + their returns may be returned to _deposited_ state on a per-proposal basis using:

	withdrawFrom(uint _offerId)

Essentially token states allow Vega to create a risk/reward structure while ensuring that non-voters tokens are not controlled by the Vega contract. The distinction between _passive_ and _deposited/staked_ tokens is simply one of ownership. In addition, states force voters to prioritize staking proposals they find the most valuable.

## Information Requests

In order to determine the value of proposals over time, Vega must frequently collect pricing data on relevant assets. However, current blockchains lack on-chain pricing information, therefore Vega must rely on an oracle.

Because the core Vega product is not in the business of providing oracle services the development team believes it would be best to mainly rely on an existing oracle system. In the event that Vega is not able to obtain information from a third party application such as Augur or Oraclize, or if there is some kind of dispute in the accuracy of the information, Vega will then default to its own decentralized oracle system.

### Centralized Oracle

[We have yet to decide on a service]

### Decentralized Oracle

[Needs clarifying]

**1.** Reporters submit a hash for a given value of a proposal during the first 100 blocks of the reporting period. `sha3(10000000, 0x0125) = 153a3b..`

**2.** Reporters submit the value in the second 100 blocks of the reporting phase to reveal the value they provided during the first 100 block reporting period. `value = 10000000`

**3.** A contract validates the submitted values by looking at the corresponding hash and making sure there is no difference from the first hash in step (1). `validValue = 10000000; if sha3(10000000, 0x0125) = 153a3b`

**4.** Sort the valid values. The number of tokens deposited per address is used to weight the given value.

**5.** Addresses that provided valid values in the "Range" are considered for voting rewards, addresses that submitted values outside of the "Range" are penalized and a portion of their rewards are burned.

-   Users are randomly assigned the proposals they are allowed to report on: this prevents collusion attacks.

-   Users deposit tokens before they are allowed to report: this creates a penalty for bad reporting.

-   Every address that reported within the allowed range is able to collect reporting rewards.

-   Rewards are proportionally distributed to the participants in the reporting process based on how much each address deposited.


## Continuous Decision Returns

Active participants are rewarded through the process of Continuous Decision Returns ("CDR"). Continuous Decision Returns allow Vega to create a democratic voting structure that holds participants accountable for decisions made over time. The accountability of participants will create a decision model that will tend to perform better than group deliberations, opinion polls, and expert prognostications because the presence of monetary risk and reward provides a great motivation for voters to become informed about their decisions. You can think of voting in Vega as similar to betting: you are forced to take risks and either earn rewards or suffer from penalties based on the outcome of the event. In essence, it's an incentive structure to promote greater performance of the fund and create opportunity for individual profit.

The following diagram illustrates the simple mechanism through which Continuous Decision Returns are determined. Market "Gain" is the potential or actual profitability of a proposal within the fund over a given period of time, **regardless of whether the proposal was executed or not**. A "yes" vote for a proposal resulting in
a Gain or a "no" vote for a proposal resulting in a loss yields a positive reward. A "no" vote for a proposal resulting in a Gain or a "yes" vote for a proposal resulting in a loss results in a penalty (realized risk).


[![Offer_Tree](https://image.ibb.co/h8TvqF/Reward_Tree.png)]()

### CDR Algorithms

Vega calculates rewards on a per-proposal-vote basis by comparing the value generated by a vote to the value generated by all other votes on all other active proposals. For simplicity we'll break down the calculation into a multi-step process:

The core of returns begins with Compound Annual Growth Rate ("CAGR"), which calculates a return on investment rate accounting for time:

```
CAGR = (current proposal value / initial proposal value) ^ (1 / Time)
```

Time is considered to be the amount of Required Exposure periods passed (initially 3 months per period) since _Information Requests_ began on a proposal. Value of a proposal at any given time is the net value of all it's assets. This calculation yeilds a return on investment value that is exponentially scaled downward after the first Required Exposure period. This return value is then multiplied by the amount of staked tokens in the vote:

```
Per Vote Return = CAGR * Stake
```

Which simply represents proportional value of an individual vote, that can then be translated into value in tokens by comparison to performance data from all voters:

```
Per Vote Reward = (Per Vote Return / Total Return) * Token Mint
```

Total Return is considered the sum of the absolute values of returns on all non-withdrawn votes, essentially all voter returns not accounting for gain/loss. This is used in a comparison of the value of a single vote to all other votes. We multiply this value by the token mint, which is a a cap on rewards/penalties at for a given time, resulting in a positive or negative token amount. This amount is added to the vote deposit when the voter address calls `withdrawlFrom()`, resulting in final reward or penalty.

The above algorithms encourage a few types of positive behavior in Vega:

- The "Token Mint" effectively acts as a range of which total voter deposits can flucuate during a Required Exposure-length interval, meaning max inflation/deflation is controllable in that interval.

- CAGR devalues returns over time, encouraging generation of value at a fast, controllable pace.

- Return devaluation over time additionally encourages rewarded voters to immediately withdraw and continue voting, or encourages penalized voters to either immediately withdraw and be fully penalized or wait to withdraw and pay in lost time.

#### Example

[clarify]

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

## Softract.io

[short description of the dev company]

### Vega Open

[description]

### Vega.Fund

[overview of the website as a tool for using vega fund]

## Conclusion

_A system that enables participants to act in an individual capacity when harnessed as a collective is able to completely disrupt the existing hierarchical structures of management._

Vega was originally conceived as a kind of public utility that allows people from all over the globe to participate and express ownership in a completely decentralized organization that lives only on the internet itself. What is most interesting about Vega is that the organization has no centralized authority and single point of failure. In a sense, you can think of Vega as this group that exists both nowhere and everywhere. It is the idea that an organization can be invisible in terms of its physical appearance, however actually manifests itself in every societal structure and region of the population connected to the internet.
