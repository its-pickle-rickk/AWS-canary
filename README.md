# What happens to a leaked AWS key

*Phoenix A honeypot project · by its-pickle-rickk · published 23 December 2026, revised 23 December 2026 · all dates UTC*

**In short.** I left working AWS access keys where automated scanners would find them, with a policy that lets a key log in and do nothing that matters. Over ten days in December 2026 I recorded what was done with them.

- **Speed.** About two thirds of the keys were first used within half an hour of being put out, and about nine in ten within the hour. One automated tool was first on about six in ten keys and dominates the timing, so these figures are not a measure of how fast attackers in general find a key.
- **Many hands.** The first user is fast and automated. More source addresses arrive over the following hours. That may be keys being passed on or sold, or more scanners finding the same bait; the record does not settle which.
- **What they want.** Most of the activity was attempts to run AI models on my account: about 2,800 attempts from 174 addresses. Checks of email-sending capacity and attempts to create new users came next.
- **What they got.** No call that costs money, sends anything or changes the account was seen to succeed. What returned an answer was free: reads, listings and a request for temporary credentials that can do no more than the key itself.
- **The provider noticed.** AWS's own monitoring flagged the abuse and wrote to me, some time after the use it reported.

**What this is not.** It is not a count of attackers, and it says nothing about what happens to a key that has real permissions, except how soon someone will try.

## The set-up, briefly

The keys were bait. Each was a real AWS access key for an account that holds nothing of value and exists only for this purpose. A policy on the key refuses everything except a short list of free actions: asking which account the key belongs to, listing the AI models on offer, and a few other listings and reads named under "How far they got". So a key passes a thief's validity check and can do nothing else.

Keys were replaced many times during the period, so the figures below are across many short-lived keys, not one. Every key except the newest was used by someone. Replacing the keys also keeps the timing clean: each first use counted below is of a key that had only just been put out, never an old key being tried again. The keys sat in configuration files of the kind web scanners request from servers. I am not publishing where, how often the keys were replaced, or any identifier of the account.

What I recorded is the account's own audit log: every API call made with a key, with its source address, the client software it reported, and the result. Calls I made myself are left out. The period is 13 to 23 December 2026, about ten days, and holds about 5,000 calls from 328 different source addresses.

## Used within the hour

**About two thirds of the keys were first used within half an hour of being put out, and about nine in ten within the hour.** Earlier versions of this report gave a median, a breakdown by ten-minute bands and a chart. I have taken them out: they were more exact than this measurement deserves, for the reason given below.

The clock starts when I put a key out, not when anyone found it. So each time is the wait to be found plus the delay before use, and across all keys I cannot separate the two.

**One tool shapes the distribution.** A single address was the first user of about six in ten keys. One automated tool dominates the timing. The figures above describe that tool, and how my bait was set up, more than they describe attackers in general. They are not a benchmark of speed.

**The fastest are several tools.** The keys used in under ten minutes were first used from five addresses. Each sent a different client name and opened with a different sequence of calls. That points to five tools, not one; a client name can be faked, and five tools need not be five people.

**I could not follow a key from fetch to use.** I can rarely tie a fetch to one key, and tools commonly fetch from one address and use the key from another: three in four first users had never fetched a bait file from me under the address they used the key from. An earlier version of this report described one case as followed end to end in about four minutes. On a second look it was a fetch by one address followed by a use from a different one, which could be coincidence, and I withdraw it.

**Then the others arrive.** Most keys were used from one or two source addresses. Later addresses kept arriving for hours after a key was put out. One key drew over a hundred addresses, about two-thirds of them a single pool of VPN or proxy exits running one client, about one call each. That pool is separate from the checker described below.

I read this as two waves: a fast automated first user, then a wider set of sources over the following hours. There are three ways to explain the second wave, and I cannot choose between them.

- **Passed on or sold.** About nine in ten of the later address-and-key pairings came from an address that never fetched a bait file from me. But so did three in four first users, so a missing fetch is weak evidence.
- **Found independently.** The bait was open to any scanner, and a tool that fetches from one address and uses from another would look exactly like a buyer.
- **One group, many machines.** An address is not an actor: one client behind a pool of exits appears as many.

## What they tried

| What was attempted | Calls | Result |
|---|---|---|
| Running an AI model | about 2,800 | none returned a result: about 2,230 refused for lack of permission, about 590 rejected as invalid before any model runs |
| Checking email-sending quota and verified senders | about 840 | all refused |
| Creating a user, group or policy, or requesting federated tokens | about 310 | all refused |
| Asking which account the key belongs to | about 340 | succeeds for any valid key |
| Listing available AI models | about 110 | succeeds; read-only and free |
| Everything else: inventory of servers, storage and databases, listing users and policies, text-message and quota checks | about 490 | about 100 read-only listings answered; the rest refused |

Figures are rounded, so the rows do not add exactly to the total.

![Bar chart of the calls in the table above: about 2,800 attempts to run an AI model, about 840 email checks, about 490 other calls, about 340 identity checks, about 310 attempts to create users or policies and about 110 model listings.](what-they-tried.png)

**Running AI models on someone else's account** is the largest use by far: about 3,000 calls to the AI model service from 217 of the 328 addresses. About 2,800 of those calls were attempts to run a model, from 174 addresses. This is often called LLMjacking: the thief's model usage is billed to the key's owner. Taken together the attempts fell about a third each on three regions, but about eight in ten addresses kept to a single one.

**One client pattern is more than half of it.** Two listing calls (`ListFoundationModels` and `ListInferenceProfiles`), then, from about half of the addresses, a fixed burst of some dozens of `Converse` calls in one region, always from one of two versions of the AWS SDK for Python. A few addresses ran the burst in three regions at once. The pattern ran from 63 addresses, mostly on consumer and hosting networks, and made more than half of all the AI-service calls.

**Email.** The next most common aim was to find out how much email the account could send and from which addresses, which is what someone does before using an account to send spam or phishing.

**Staying in.** About 310 calls tried to create a new user, group or policy or to obtain longer-lived tokens. Any of these, on a key with the rights, would let the thief keep access after the stolen key is revoked.

**The most frequent first user goes straight for persistence.** One automated source, a single address, was the first to use about six in ten of all keys. Its first call on a key is always an attempt to create a new user in the account (`CreateUser`), before even an identity check, followed by a look at the verified email senders (`ListVerifiedEmailAddresses`).

**One source visibly does both jobs.** A separate source scans for exposed key files and uses the keys itself, mainly for identity and quota checks. It also made the fastest first use of all, about a minute. It fetches almost continuously, so no one fetch can be tied to one key. Others may well collect their own keys from addresses I cannot connect to them. I describe this one by behaviour only.

## How far they got

No call that costs money, sends anything or changes the account was seen to succeed. No successful attempt to run an ordinary model call was observed, in this period or in any earlier record I hold.

What did return an answer, by class: identity and account reads; the list of available AI models; a few list and describe calls, such as the names of storage buckets and the list of regions; and a request for temporary credentials (`GetSessionToken`). That call re-issues short-lived credentials for the same identity: it needs no permission and grants nothing new, so the new credentials carry the same restrictions. The federated-token call in the table (`GetFederationToken`) is a separate, privileged action, and the policy refused it. None of the answered calls is billed or changes anything. The bucket listing returns names only, and no call ever read, or even named, a bucket or anything in one.

Attempts to run a model failed in two ways. Most were refused by the policy for lack of permission. The rest were rejected by the AI service at input validation, before a model runs, with the message that the model identifier supplied is invalid: the caller asked for a model name the service does not recognise. The log holds no successful model invocation. I draw "no model ran" for the second group from how the service works and from the absence of any success in the log; the log itself records only that an error came back. One limit applies, and it is specific. The ordinary calls (`InvokeModel`, `Converse`) appear in the log in their thousands as refused attempts, so for those the absence of any success means something. No streaming call appears at all, with any outcome. AWS's documentation says the streaming forms are recorded in the same way, which would mean nobody tried one, but my own data cannot confirm that. The documentation also says bidirectional-stream, asynchronous and agent calls are a different class of event that is not recorded by default. So my claim is limited to this: no ordinary model call succeeded. For the other kinds I saw none, and might not have seen one. The account's bill is a second check, but a partial one. When I last looked, about a week before the end of the period, it showed no charge for model use or for anything else these callers did, only a few cents unrelated to their activity. That covers only the first few days of the ten.

The two failures happen at different stages. The service checks the model name first and the caller's permission second. A request with an unrecognised name never reaches the policy; a request with a valid name does, and throughout this period the policy refused every one. An earlier version of this report said the policy had been tightened shortly before the period. I cannot support that. In a short stretch just before the period, every model call on record carried an unrecognised name, so the policy was never put to the test, and the record does not show what it would have done with a valid request. Nothing ran then either, but in that stretch it was the callers' mistakes that stopped them, not a refusal I can demonstrate.

## One checker, two networks

One tool shows what an automated "is this key good for AI?" check looks like. It ran the same script on many of the keys. Each run was about ten calls in ten to twenty seconds, in this order: one identity check (`GetCallerIdentity`), six attempts to run a model (`Converse`, occasionally four) starting about three seconds later and spread over three regions, then three email-quota checks (`GetSendQuota`). Each run was spread over three to seven addresses in a single /24 block at once.

- Until 17 December it ran from `85.203.45.0/24` (announced by M247 Europe, AS9009).
- From later on 17 December it ran from `173.239.216.0/24` (announced by F.N.S. Holdings, AS206092).
- It was last seen on 22 December.

The same pair of client libraries, one for the identity and quota calls and an asynchronous one for the model calls, and the same ten-call script appear on both sides of the change, so I take it to be the same tool and not a new actor. Both networks are commonly used for commercial VPN exits, which is my inference about them. The names are those of the networks announcing the blocks, checked on 23 December 2026; they say nothing about where a user is. Network labels throughout come from the public iptoasn.com address-to-network dataset, in a copy dated 18 December 2026, with RIPEstat for the few addresses it lacked. I have not established whether the change was a deliberate move or a VPN provider reassigning its exits.

## Where the calls came from

Each source address is labelled by the kind of network it sits in, from the same routing database. The labels are judgments about networks, not about the people behind the addresses.

| Kind of network | Addresses | Share of addresses | Share of all calls | Share of AI-service calls |
|---|---|---|---|---|
| Hosting associated with VPNs and proxies | 209 | 64% | 10% | 10% |
| Consumer fixed-line provider | 54 | 16% | 20% | 31% |
| Hosting and cloud | 39 | 12% | 60% | 46% |
| Mobile carrier | 3 | 1% | 5% | 8% |
| Tor exit | 2 | 1% | under 1% | under 1% |
| Unclear | 21 | 6% | 5% | 5% |

- **Many addresses, few calls.** The VPN and proxy addresses are numerous and nearly idle. Two large pools make up most of them: the checker's second network, at a few calls per address, and the separate pool that crowded onto one key, at about one call per address. Each is one client rotating through a pool of exits, not hundreds of users.
- **Few addresses, most calls.** A handful of hosting servers make 60% of the calls, the most frequent first user among them.
- **Consumer and mobile addresses are probably not people at home.** The client pattern described above ran on about seven in ten of the consumer addresses, on two of the three mobile ones, on about four in ten hosting addresses and on a few others. One tool on that many kinds of network is what proxy exits on other people's connections look like. That is an inference; I verified no address, and I list none.
- **Three mobile addresses, 5% of calls.** Two of them each made a single burst of about 110 calls in under a minute, the same client pattern run in three regions at once.

So the count of addresses is not a count of people, and "64% of addresses" does not mean 64% of attackers used a VPN.

## The provider notices

AWS detected the abuse itself and sent notices headed "Irregular AWS Access Key Activity". Each says that AWS Security routinely monitors for irregular activity and detected some related to an access key. It names the key and cites one call made with it: the action, the time, the source address and its country. It asks for the key to be rotated and then deleted, "not just disable it", and says AWS may throttle or limit usage until the credentials have been rotated.

- **Use, not exposure, is what was reported.** Each notice cites a specific API call as the irregular activity. That is what AWS tells the customer; it does not show how AWS came to look at the key.
- **The call cited was a harmless one.** In the notices I hold it was a read-only call: listing the AI models on offer in most of them, a messaging or email quota check in the others. AWS flagged the key on activity that cost nothing.
- **No detection product is named.** The notice says only that AWS Security monitors for irregular activity, and links to AWS's general guidance on compromised credentials.
- **Delete, not disable.** That is what the notice asks for.
- **The notice trails the abuse.** Each notice reached me some time after the call it cites, and that call need not be the first made with the key. The keys were in use long before: most within the hour.

Most of the notices could be matched to a key, and in each of those I had already replaced the key by the time the notice arrived. That is a fact about my set-up and says nothing about AWS's speed. The rest I have not yet checked against my records.

The notices led to no restriction that I could see: the account kept working normally, and operations that AWS's quarantine for compromised keys would block kept succeeding. I infer from that that no quarantine was applied. I have not read the key's policy list to confirm it.

## What a defender can take from this

- **Assume a leaked key is used within the hour.** Here, about nine in ten were. A response measured in days comes after the event.
- **The first calls are recognisable.** An identity check, then model-invocation attempts and quota checks spread over three regions and several addresses within seconds, from a key that has never done that before. Alert on that pattern, not on spend.
- **Watch for new users and policies.** The most frequent first user's first move was to create a user. On a key with the rights, revoking the key would not remove that user.
- **A locked key makes a safe tripwire, if the lock is tested.** A key that can identify itself and list models looks alive to a checker. But a refusal you have not seen is not a refusal you can count on: for a short stretch before this period, every model call I recorded failed for a reason of its own before my policy was ever tested. Test the policy yourself against the calls you fear before putting the key out.
- **Do not wait for the provider's notice**, and when it comes, delete the key.

## What I did not do

- I contacted no source address and visited no attacker system.
- I ran no model and sent nothing on anyone's behalf; the keys could not.
- I did not stop when AWS wrote. Each key a notice named was deleted, which is what the notice asks, but I went on putting out new ones for the rest of the period. That was the point of the exercise.

## Indicators

Behaviour, which lasts longer than addresses:

- **The checker.** On one key, inside a minute: `sts:GetCallerIdentity`, then `bedrock-runtime` `Converse` across three regions, then repeated `ses:GetSendQuota`, from several addresses of one /24. Clients: the AWS SDK for Python, and aiobotocore for the model calls.
- **The most frequent first user.** `iam:CreateUser` as the first call ever made with a key, then `ses:ListVerifiedEmailAddresses`.
- **The bulk model user.** `ListFoundationModels` and `ListInferenceProfiles`, then within minutes dozens of `Converse` calls over several regions, from a key never seen before.

Client names are easy to change, so key rules on the sequence of calls.

Networks used by the checker described above:

| Block | Network | Seen |
|---|---|---|
| `85.203.45.0/24` | announced by M247 Europe (AS9009) | up to 17 December 2026 |
| `173.239.216.0/24` | announced by F.N.S. Holdings (AS206092) | 17 to 22 December 2026 |

These are shared VPN exit ranges. Other people use them, and their presence in a log is a prompt to look, not proof of abuse.

The most frequent first user described above:

| Address | Network | Seen |
|---|---|---|
| `78.153.140.80` | announced by HOSTGLOBAL.PLUS (AS202306) | 13 to 23 December 2026 |

This is a rented hosting server used for this activity. Public internet-scan data shows no public service on it; I did not probe it myself. It ran this one job at all hours for the whole period, and it sits in the same /24 as four addresses doing the same thing that I listed in [an earlier report on LLMjacking](https://its-pickle-rickk.github.io/LLMjacking_report1126/). It never fetched a bait file from me, so I do not know where it gets its keys. I cannot tell whether whoever rents the server is the one running the job. I list no other single address.

## Limits

- One account, one kind of bait, ten days.
- Keys were short-lived. Anyone slow to use a key, including anyone who bought one later, found it dead and left no record. The second wave described above is therefore undercounted, and by how much I cannot measure.
- Network labels come from a routing database and network names, and are judgments.
- The fetch record can tie a fetch to a use only by address.
- Results are as recorded in the account's audit log. It demonstrably records the ordinary model calls. It shows no streaming, bidirectional or asynchronous call at all, and for those kinds I cannot show it would have. The bill, last checked about a week before the period ended, showed no usage charges. That supports the log for the first few days only, and it is a total, not a record of each call.
