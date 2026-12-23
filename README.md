# What happens to a leaked AWS key

*Phoenix A honeypot project · all dates UTC*

**In short.** I left working AWS access keys where automated scanners would find them, with a policy that lets a key log in and do nothing that matters. Over ten days in December 2026 I recorded what was done with them.

- **Speed.** Half of the keys were first used within about 25 minutes of being exposed, and about 94% within an hour.
- **Many hands.** The first user is fast and automated. More source addresses arrive over the following hours, which is consistent with keys being passed on or sold.
- **What they want.** Most of the activity was attempts to run AI models on my account: about 2,800 attempts from 217 addresses. Checks of email-sending capacity and attempts to create new users came next.
- **What they got.** No call that costs money, sends anything or changes the account returned a success. Only free read-only calls returned an answer.
- **The provider noticed.** AWS's own monitoring flagged the abuse and wrote to me. In every case I could match a warning to a key, that key had already been deleted when the warning arrived.

**What this is not.** It is not a count of attackers, and it says nothing about what happens to a key that has real permissions, except how soon someone will try.

## The set-up, briefly

The keys were bait. Each was a real AWS access key for an account that holds nothing and exists only for this purpose. A policy on the key refuses everything except a short list of free, read-only actions, such as asking which account the key belongs to and listing the AI models on offer. So a key passes a thief's validity check and can do nothing else.

Keys were replaced many times during the period, so the figures below are across many short-lived keys, not one. Every key except the newest was used by someone. Replacing the keys also keeps the timing clean: each first use counted below is of a key that had only just been put out, never an old key being tried again. I am not publishing how the keys were exposed, how often they were replaced, or any identifier of the account.

What I recorded is the account's own audit log: every API call made with a key, with its source address, the client software it reported, and the result. Calls I made myself are left out. The period is 13 to 23 December 2026, about ten days, and holds about 5,000 calls from 328 different source addresses.

## Used within minutes

**From exposure to first use: a median of about 25 minutes.** The middle half of keys were first used between 19 and 35 minutes after exposure. The fastest was used after about a minute, the slowest after about an hour and three quarters. About 8% were used within ten minutes and about 94% within the hour.

This is measured from the moment a key was created and put in place. If there was any delay before it became visible, the true times are a little shorter.

| Minutes from exposure to first use | 0–10 | 10–20 | 20–30 | 30–40 | 40–50 | 50–60 | over 60 |
|---|---|---|---|---|---|---|---|
| Share of keys, rounded | 8% | 19% | 40% | 14% | 3% | 11% | 6% |

![Column chart of the share of keys first used in each time band after exposure, from the table above; the tallest column is 20 to 30 minutes at about 40%.](first-use.png)

The keys used in under ten minutes were first used from five different addresses, so the speed is not one actor's.

**One case followed end to end: about four minutes.** In a single case I could trace both ends. An automated scanner fetched the file holding a key, and the key was first used about four minutes later. That is one example and not a typical value; the median above is the measure across all keys.

**Then the others arrive.** Most keys were used from one or two source addresses. Counting every pairing of a key and an address, an address's first call on a key came a median of about an hour and forty minutes after the key was exposed, and some came many hours later. One key drew over a hundred addresses, about two-thirds of them a single pool of VPN or proxy exits running one client.

I read this as two waves: a fast automated first user, then a wider set of sources over the following hours. An address is not an actor: one client behind a pool of exits appears as many. That fits keys being shared or sold on. The log cannot tell a sale from one group using several machines, so I state it as a reading and not as a finding.

## What they tried

| What was attempted | Calls | Result |
|---|---|---|
| Running an AI model | about 2,800 | none returned a result: about 2,230 refused for lack of permission, about 590 rejected as invalid before any model runs |
| Checking email-sending quota and verified senders | about 840 | all refused |
| Creating a user, group or policy, or requesting federated tokens | about 310 | all refused |
| Asking which account the key belongs to | about 340 | succeeds for any valid key |
| Listing available AI models | 110 | succeeds; read-only and free |

**Running AI models on someone else's account** is the largest use by far: about 3,000 calls to the AI model service from 217 of the 328 addresses, about 2,800 of them attempts to run a model. This is often called LLMjacking: the thief's model usage is billed to the key's owner.

**Email.** The next most common aim was to find out how much email the account could send and from which addresses, which is what someone does before using an account to send spam or phishing.

**Staying in.** About 310 calls tried to create a new user, group or policy or to obtain longer-lived tokens. Any of these, on a key with the rights, would let the thief keep access after the stolen key is revoked.

**The most frequent first user goes straight for persistence.** One automated source, a single address, was the first to use about six in ten of all keys. Its first call on a key is always an attempt to create a new user in the account, before any look around.

**One actor both finds keys and uses them.** A separate actor scans for exposed key files and uses the keys itself, mainly for identity and quota checks. I describe it by behaviour only.

## How far they got

No call that costs money, sends anything or changes the account was seen to succeed. No successful attempt to run a model was observed, in this period or in any earlier record I hold.

What did return an answer, by class: identity and account reads; the list of available AI models; a few list and describe calls, such as the names of storage buckets and the list of regions; and a request for temporary credentials, which carry the same restrictions as the key. None of these is billed, changes anything or exposes any content.

Attempts to run a model failed in two ways. Most were refused by the policy for lack of permission. The rest were rejected by the AI service as invalid requests, which happens before a model runs: for example when the caller names a model the account has not been given access to. The log holds no successful model invocation. I draw "no model ran" for the second group from how the service works and from the absence of any success in the log; the log itself records only that an error came back. One limit applies: AWS does not guarantee that its log of such calls is complete. The account's bill is a second check, and it agrees: for the period it shows no charge for model use or for anything else these callers did. The only cost was a few cents, incidental and unrelated to their activity.

Shortly before the period reported here, the policy did not yet refuse model calls by itself, and the calls made then failed at the service's own validation instead. The policy was tightened by the start of this period. No successful invocation was observed in either state.

## One checker, two networks

One tool shows what an automated "is this key good for AI?" check looks like. It ran the same script on many of the keys. Each run was ten calls in ten to twenty seconds: one identity check, three email-quota checks and six attempts to run a model (two runs had four). Each run was spread over three to seven addresses in a single /24 block at once.

- Until 10:20 on 17 December it ran from `85.203.45.0/24` (M247, Romania).
- From 19:02 on 17 December it ran from `173.239.216.0/24` (F.N.S. Holdings, Cyprus).
- It was last seen at 18:48 on 22 December.

The client software and the ten-call script were the same on both sides of the change, so I take it to be the same tool and not a new actor. Both networks are commonly used for commercial VPN exits; the network names come from a routing database on my own machine. I have not established whether the change was a deliberate move or a VPN provider reassigning its exits.

## Where the calls came from

Each source address is labelled by the kind of network it sits in, from a routing database on my own machine. The labels are judgments about networks, not about the people behind the addresses.

| Kind of network | Addresses | Share of addresses | Share of all calls | Share of AI-service calls |
|---|---|---|---|---|
| Hosting associated with VPNs and proxies | 209 | 64% | 10% | 10% |
| Consumer fixed-line provider | 54 | 16% | 20% | 31% |
| Hosting and cloud | 39 | 12% | 60% | 46% |
| Mobile carrier | 3 | 1% | 5% | 8% |
| Tor exit | 2 | 1% | under 1% | under 1% |
| Unclear | 21 | 6% | 5% | 5% |

- **Many addresses, few calls.** The VPN and proxy addresses are numerous and nearly idle: two large pools make up most of them, at about one call per address. That is one client rotating through a pool of exits, not hundreds of users.
- **Few addresses, most calls.** A handful of hosting servers make 60% of the calls, the most frequent first user among them.
- **Consumer providers are not home users.** In credential abuse such addresses are often proxies running on other people's connections. I verified none of them, and I list none.

So the count of addresses is not a count of people, and "64% of addresses" does not mean 64% of attackers used a VPN.

## The provider notices

AWS detected the abuse itself and sent notices headed "Irregular AWS Access Key Activity". Each says that AWS Security routinely monitors for irregular activity and detected some related to an access key. It names the key and cites one call made with it: the action, the time, the source address and its country. It asks for the key to be rotated and then deleted, "not just disable it", and says AWS may throttle or limit usage until the credentials have been rotated.

- **Use, not exposure, is what was flagged.** Each notice cites a specific API call as the irregular activity, so what AWS reports is use of the key, not the key being found in a public place.
- **The call cited was a harmless one.** In the notices I hold it was a read-only call: listing the AI models on offer in most of them, a messaging or email quota check in the others. AWS flagged the key on activity that cost nothing.
- **No detection product is named.** The notice says only that AWS Security monitors for irregular activity, and links to AWS's general guidance on compromised credentials.
- **Delete, not disable.** That is what the notice asks for.
- **The notice trails the abuse.** Each notice reached me some time after the call it cites, and that call need not be the first made with the key. The keys were in use long before: half within 25 minutes.

Most of the notices could be matched to a key. In every one that could, the key had already been deleted when the notice arrived. The rest could not be matched because I did not have the key they named, not because the check failed.

The notices led to no restriction that I could see: the account kept working normally, and operations that AWS's quarantine for compromised keys would block kept succeeding. I infer from that, and not from reading the policy list directly, that no quarantine was applied.

## What a defender can take from this

- **Assume a leaked key is used within the hour.** Half were used within 25 minutes. A response measured in days comes after the event.
- **The first calls are recognisable.** An identity check, then quota checks and model-invocation attempts spread over several regions and addresses within seconds, from a key that has never done that before. Alert on that pattern, not on spend.
- **Watch for new users and policies.** The most frequent first user's first move was to create a user. On a key with the rights, revoking the key would not remove that user.
- **A deny-everything policy makes a safe tripwire.** A key that can identify itself and list models looks alive to a checker and can do no harm.
- **Do not wait for the provider's notice**, and when it comes, delete the key.

## What I did not do

- I contacted no source address and visited no attacker system.
- I ran no model and sent nothing on anyone's behalf; the keys could not.

## Indicators

Behaviour, which lasts longer than addresses:

- A ten-call run in ten to twenty seconds from a new key: one identity check, three email-quota checks, six model-invocation attempts, spread over three to seven addresses of one /24.
- A first call that tries to create a user.

Networks used by the checker described above:

| Block | Network | Seen |
|---|---|---|
| `85.203.45.0/24` | M247, Romania | up to 17 December 2026 |
| `173.239.216.0/24` | F.N.S. Holdings, Cyprus | 17 to 22 December 2026 |

These are shared VPN exit ranges. Other people use them, and their presence in a log is a prompt to look, not proof of abuse. I list no single addresses.

## Limits

- One account, one kind of bait, ten days.
- Keys were short-lived. Anyone slow to use a key, including anyone who bought one later, found it dead and left no record. The second wave described above is therefore undercounted, and by how much I cannot measure.
- Network labels come from a routing database and network names.
- Results are as recorded in the account's audit log, which is not guaranteed to hold every model call. The bill for the period shows no usage charges, which supports the log but is a total, not a record of each call.
