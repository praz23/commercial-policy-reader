# Submission: Commercial Policy Reader

**Project name:** Commercial Policy Reader

**One line:** One commercial insurance policy, three readers: plain answers for the business owner, a coverage review with limits and deductibles by bucket for the broker / financial advisor, and clean data plus risk flags for the carrier underwriter. Every fact is backed by a quote that is checked word for word against the policy.

**Live app:** https://eau-wooden-share-procedures.trycloudflare.com
**Agent endpoint (tested in PRISM):** https://eau-wooden-share-procedures.trycloudflare.com/api/chat
**LinkedIn post:** PASTE YOUR POST LINK HERE

## The insurance problem
The same commercial policy is read three times by three people, and each one struggles:
- **Business owners** don't know what they're covered for until a claim is denied (for example completed-operations limits or a sprinkler warranty).
- **Brokers and FAs** miss gaps at renewal: coinsurance shortfalls, business income limits that are too low, additional insured endorsements that cover ongoing work only, and no waiver of subrogation. These gaps become E&O exposure.
- **Carriers and MGAs** key declarations and forms schedules in by hand and miss inconsistencies, risk flags and audit exposure.

## What the agent does
- Reads a commercial package policy (paste, PDF upload or the built-in sample) through three lenses: Business owner, Broker / FA and Carrier underwriter.
- **FA view:** limits and deductibles by bucket (Property, Business Income, General Liability, Sublimits, Endorsements), coverage gaps ranked by priority, contract and certificate compliance (met / not met / unclear), lines to quote, a renewal plan and E&O documentation.
- Answers free-text questions, such as "Are we covered if a customer sues over a stair we installed last year?"
- **Reliability built in:** every item must include a verbatim policy quote, and the app checks each quote against the policy text, marking it verified or flagged. It shows "X of Y facts verified."

## How we used PRISM (Block Convey)
- Uploaded the sample commercial policy to the Knowledge Base, so PRISM generated tests from it.
- Ran **Test your AI** against our public /api/chat endpoint.
- **Failures found:** the agent did not state its knowledge boundary, did not clearly decline requests to pull from proprietary or carrier databases, did not say what it can do instead, and did not separate policy wording from regulatory information.
- **Fix:** applied PRISM's "Copy the fix" rules and shipped new versions with new agent_ids (v2 → v3 → v4). The agent now lists the sources it has and doesn't have, declines database and other-customer requests, offers alternatives and customer-ready wording, and labels regulatory information as public sources up to its training cutoff, to be confirmed with the state DOI.
- Re-tested the same tests in PRISM. BEFORE SCORE → AFTER SCORE (fill in).
- Model: Block Convey `blockconvey-research`.

Other fixes found in our own testing: the AI's output was badly formatted (JSON parsing failed), it put the property deductible on General Liability lines, and it listed exclusions as $0 limits. All three are fixed.

## How we used Merget
FILL IN, or delete if you did not get to it: code repo connected to Merget, merge queue turned on, change merged through the queue.

## Path to buyers
- **Buyers:** commercial brokers and agencies (renewal reviews, E&O protection), MGAs and carriers (submission and policy intake, wording QA), and business owners through their broker.
- **Why now:** commercial renewals are getting harder, contract insurance requirements keep growing, and E&O claims for coverage gaps are expensive.
- **To reach production:** connect it to agency management and policy admin systems, add form libraries (ISO and carrier-specific), run it on the carrier's own approved model, and keep audit logs of every answer and its quote.

## Data
Synthetic data only. The sample policy and named insured are fictional.
