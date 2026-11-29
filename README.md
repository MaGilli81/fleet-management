# Fleet Management at Scale

A reference architecture for running cloud, edge and inherited Kubernetes clusters as one fleet, from a single source of truth in Git.

**[Read the deck (PDF, 11 slides)](Fleet_Management_at_Scale.pdf)**

The deck is written for three readers at once: someone who owns the business outcome, someone who owns the architecture, and someone who gets called when it breaks. It ends with what the approach costs, because every version of this design has a bill attached.

## The scenario

Lakeshore Markets is a fictional retailer. I made it up so the design has something concrete to stand on. Its estate is the kind you inherit rather than choose:

- GKE clusters in Google Cloud
- bare-metal clusters in about 2,000 stores, on Google Distributed Cloud
- EKS clusters that arrived with a merger
- sign-in through Entra ID
- some stores still running hand-imaged VMs

That is three environments and three toolchains. The job is to manage all of them as one fleet, declaratively.

## The problem

Clusters drift. One store matches the design, one was hand-edited during an incident, one was built from an old runbook, and for one of them nobody knows. Each of those edits was reasonable when it was made. Without a single place that says what every cluster should be, and something that keeps them there, the fleet turns into 2,000 separate questions.

## The design, in three steps

### 1. Merge is the release, and every cluster pulls it

![Git and CI publish signed config to a registry; every cluster pulls it over outbound HTTPS](diagrams/01-merge-is-the-release.png)

An engineer opens a pull request. CI tests and signs the change, then publishes config and images to Artifact Registry. Each cluster runs Config Sync and pulls its own config from the registry over outbound HTTPS on port 443. Nothing central pushes, and no inbound port is opened into a store or a cloud. Policy is enforced inside each cluster, so a change that breaks the rules is refused before it lands.

Terraform (with Ansible for the stores) builds each cluster once and joins it to the fleet. After that, Git is the only way a cluster changes.

### 2. One fleet, and one door in when you need it

![All clusters are members of one fleet; engineers reach any cluster through the Connect gateway](diagrams/02-one-fleet-one-door.png)

All three kinds of cluster join one fleet. Fleet membership and labels decide which config and policy a cluster gets, and they give you one view of sync status. Labels also define rollout waves: a canary region first, then the next, then everyone.

When someone has to get into a cluster, they go through the Connect gateway as themselves, and the session is logged. There is no VPN to the stores. Clusters outside Google Cloud run a Connect Agent that opens the link from the inside.

### 3. Identity, secrets and visibility complete the picture

![Workload identity, central secrets and one observability view added to the same fleet](diagrams/03-identity-secrets-visibility.png)

Workload identity federation swaps each cluster's own token for short-lived access, so no long-lived keys are stored on a cluster. Secret Manager holds the secrets and an operator syncs them into each cluster. Metrics and logs from every cluster land in one place.

## Three seats, three answers

| Seat | Question | Answer |
|---|---|---|
| Business | Does this slow us down or speed us up? | A new store is one pull request. A patch is one merge: canary in minutes, 2,000 stores in an afternoon. The only thing that gets slower is an untested change reaching every store. |
| Technical | Will it hold at our scale, across our clouds? | Each cluster pulls its own config, so 2,000 stores is 2,000 small jobs and an offline store blocks no one. The mechanism is the same on GKE, bare metal and EKS. |
| Operational | What happens at 3am? | One view says which store and why. One logged door in, as yourself. A hand fix holds until morning, then goes into Git. |

## What it costs

- **A subscription.** Fleet features on clusters outside Google Cloud are billed per vCPU-hour, so every store and every AWS cluster counts. Check Google Cloud's current pricing before you size this.
- **A break-glass path.** Drift correction will undo a human's fix at 3am unless you have designed a way to pause it.
- **Real gates.** Rollout waves are only as good as the checks between them.
- **Discipline.** The model only works once direct write access to clusters is removed.

The tooling has a price on the invoice. The habits around it decide whether it pays back.

## Where to start

1. **Watch only.** Put the agent on one non-production cluster for four weeks. It reports drift and corrects nothing.
2. **The boring layer.** Manage namespaces, RBAC and network policy from one repository, on a few clusters.
3. **Grow in waves.** A few stores, then a region, then everyone, with each wave a fleet label. Bring the AWS clusters in the same way.

If the drift report comes back clean, stop there. You learned that cheaply.

## What's in this repository

| Path | What it is |
|---|---|
| `Fleet_Management_at_Scale.pdf` | The deck, 11 slides |
| `diagrams/01-merge-is-the-release.png` | Step 1: Git, CI, registry, pull-based sync |
| `diagrams/02-one-fleet-one-door.png` | Step 2: fleet membership and the Connect gateway |
| `diagrams/03-identity-secrets-visibility.png` | Step 3: the complete architecture |

## Notes

- "OPA Policies" in the diagrams is Policy Controller, Google's managed build of OPA Gatekeeper. Config Sync and Policy Controller were previously sold together as Anthos Config Management.
- The design uses Google Cloud's fleet tooling because that is what I have run. The pattern (pull-based sync, policy in the cluster, outbound-only links, one audited way in) carries over to Argo CD or Flux with a different fleet manager.
- Store counts, regions and company names are illustrative. Product names and logos belong to their owners.

## About

I'm Matt Gilliam, a platform engineer. I spent five years as a hybrid cloud edge engineer, onboarding application teams onto Google Distributed Cloud edge clusters and running GitOps and fleets in production. The costs listed above are the ones I ran into.

You're welcome to reuse the ideas and adapt the diagrams. A link back is appreciated. If you would draw any of this differently, open an issue.

## License

The deck, diagrams and text are licensed under [CC BY 4.0](LICENSE).
