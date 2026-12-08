# Open Co-Audit

[Andrew Dickson](https://www.lesswrong.com/users/andrew-dickson)


## *A Technical Verification Solution Targeting Rapidly-Deployable Treaty Grade Workload Classification for Pacing Based on Open Models with No Performance Penalties.*
------------------------------------------------------------------------------------------------------------------------------------------------------------------------

*Author’s Note: We recognize this design may well be outside the current Overton window. The frontier AI companies would likely be resistant to an open weight model restriction and the idea of foreign inspectors in domestic data centers would be unattractive to governments. Nonetheless, we see one important goal of developing technical verification solutions for AI governance as identifying realistic, quickly-deployable global options that enable governments to ‘pace the frontier’ in circumstances where they have a genuine concern that loss of control is possible. In such scenarios, we need options that are ready today - especially if* [*government response*](https://blog.peterwildeford.com/p/the-scramble-getting-in-position) *to superintelligence “will feel less like the Nuclear Nonproliferation Treaty and more like the Cuban Missile Crisis.” In such a world, unprecedented measures are on the table – for example, shutting down data centers or removing GPUs from racks. It is scenarios like these in which we believe Open Co-Audit becomes viable and even desirable, as an alternative which keeps compute usable while being deployable within a reasonable timeframe. We hope that better and more flexible technical verification designs emerge before they are needed by governments, but we also believe in the value of having at least one design that can be deployed quickly as a critical emergency preparedness measure against extreme loss of control risks. For this reason we believe that it is worthwhile to probe the technical viability of this design ahead of the time when it may be needed.*

*This design represents the views of the author only and does not represent the views of Lucid Computing or anyone else at the company.*

  
# Overview

Open Co-Audit is a technical verification solution for [workload classification](https://arxiv.org/pdf/2403.08501) in a [bilateral or multinational treaty](https://arxiv.org/pdf/2506.15867) for pacing frontier AI. Up to this point, the technical verification ecosystem has had difficulty developing workload classification solutions *that can securely and reliably classify*[^0gv1tymu311l] *training while also being technically feasible and deployable under real world conditions today*, primarily because there are a number of competing concerns that are difficult to solve for all at once:

  

1.  Enforcing security of the verification solution deployment itself – both protocol and physical infrastructure to a level of robustness that is resilient to attack by well-resourced state actors.
2.  Enforcing security of end-user inference data (prompts and responses) to a very high level of fidelity with 100% coverage.
3.  Support for private model weights (and enforcing their security against the verifier).
4.  Reliable classification of a large percentage of total workloads – especially the ability to verify that compute is not being used for pre-training.
5.  Ensuring compute is still usable for inference, with little or no performance penalty.
6.  The solution must be rapidly deployable at a global scale.

  

So far, most solutions (e.g. [compartmentalization](https://openreview.net/pdf?id=ajrtHuFw2S), [network tap-based designs](https://openreview.net/forum?id=qtgG5HZSsk) and [ZKP-based approaches](https://cdn.jsdelivr.net/gh/JamesPetrie/VerInf@main/paper.pdf)) have explored relaxing constraints (4), (5) and (6) to obtain strong results on (1), (2) and (3). In other words, researchers have focused on designs that can support private model weights and high security for end user data, but which will require longer development and deployment timelines and higher costs (compartmentalization, network taps) or may introduce performance penalties or leave a percentage of workloads unclassifiable (ZKP + resource exhaustion).

In this document we explore a new technical verification design, “Open Co-Audit”, which explores relaxing constraints (2) – and to a lesser extent (3) – with the goal of obtaining stronger results on (4) (5) and (6). In other words, by targeting support for open weight models and taking a more flexible stance towards end-user inference data privacy[^0gnh94fb1gt], we believe Open Co-Audit can be made production-ready and deployable quickly to support a verifiable international treaty to pace the frontier today. Additionally, the solution enables treaty parties to continue serving inference to customers with no performance penalties and allows for exact and reliable classification of close to 100% of all workloads.[^h5w3txdt5pc]

  

# Open Co-Audit Protocol Design and Requirements

![open_coaudit_facility_exterior.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796677665/lexical_client_uploads/n2hyclortuvybjq8wcod.png)

*Figure 1: Open Co-Audit Protocol Design and Security Model*

  

From a high-level, Open Co-Audit asks the question:

*“Assuming treaty parties are only allowed to run a single, shared, open software stack for inference (and other permitted workloads, including training) in all compute facilities and that IT staff from each side are continuously embedded onsite in each other’s facilities to ensure compliance. Under these conditions, can we ensure robust and reliable classification of all workloads and make the solution rapidly deployable at global scale?”*

The remainder of this document attempts to answer this question in the affirmative. Specifically, Open Co-Audit is a technical verifications solution for workload classification that requires treaty parties to agree to the following:

  

1.  All treaty parties must cooperatively develop an open source software stack, which will be used exclusively for operating all workloads in all compute facilities.
2.  All parties must forward deploy IT staff in each other’s compute facilities, to function as embedded auditors and mutually ensure that only the approved software stack is being used and that no unpermitted workloads are being run.
3.  The default data privacy expectation for end user inference data is that it will remain encrypted in transit and at rest and that counterparty IT staff are prohibited from directly accessing it (egregious violations punishable within the terms of the treaty) but all parties recognize that inference data will not be secured against the counterparty to anything like an [OC5](https://www.rand.org/content/dam/rand/pubs/research_reports/RRA2800/RRA2849-1/RAND_RRA2849-1.pdf) level or 100% coverage.

We elaborate these requirements in greater detail below.

## “Open Source” Can Be World-Open or Treaty-Parties-Open

The protocol is explicit in providing no privacy guarantees for private model weights, so the expectation is that all treaty parties will run inference with open weight models of their choosing. In principle this could be the same set of model weights for each party, but would likely be different sets of weights in practice, since different treaty parties may prefer different fine tunes or likely entirely different base models, to reflect their language and cultural preferences and also to address potential [security risks](https://arxiv.org/abs/2401.05566).

An important note on the definition of “open source” for the purposes of this protocol is that, strictly speaking, it is only required that the model weights and software stack be “open” between the treaty parties. For example, it could be that these software components are not made “open” in the sense of ordinary open source software, but are instead developed as a private collaborative effort between the treaty parties. Or alternatively, the model weights and software stack could be developed completely in the open as ordinary open source software, with contributions and review from the general public, including independent AI safety researchers, industry and policy people. A hybrid design is also possible where some components are released to the general public as fully open source, whereas others are shared only privately between treaty parties.

There are significant tradeoffs around this decision that are beyond the scope of this document to consider, but which would be worthwhile to analyze in detail. For example, designating the model weights world-open may lead to significant misuse risks by the general public, especially as capabilities continue to increase, but on the other hand keeping them private may lead to less transparency and less ability for independent researchers to utilize them in [AI safety related investigations](https://metr.org/hugging-face-incident-report-aug-2026.pdf) or for important areas of research like technical AI alignment. Similar tradeoffs exist throughout the rest of the stack.

One possible concern with all parties being required to use open models, is that generally the US perceives itself as being ahead of China [by about 7 months](https://epoch.ai/data-insights/us-vs-china-eci) or so at the frontier in terms of model capabilities. In light of this, the US may be unwilling to consider any treaty that requires it to forfeit its lead. A potential solution to this difficulty could be for different countries to agree to run different sets of open model weights at different capability levels (e.g. a treaty could stipulate that China would run a set of weights that is roughly 7 months behind the US weight set in capability)[^t4k8q39x8nl].

## Open Source Software Stack and Compliance Tooling

The treaty participants must cooperatively develop an open source software stack[^6aey1ba1953] for running permitted workloads and enforcing compliance. This stack is the only software that treaty parties will be permitted to run inside any of their compute facilities. It will likely include at least the following types of software:

### **1\. Resource Management Tools**

These are the tools that allocate and manage resources across the compute facility, including scheduling jobs, assigning GPUs and memory to VMs, provisioning machines, managing storage and network configuration. The stack also includes the operating system images and any container or other execution environment used to run approved workloads. The expectation is not that the parties would build all of this from scratch, but that they would agree on a common set of open source components and configurations drawn mostly from existing OSS solutions which can then be extended, inspected and maintained by all parties. Existing projects that could serve as starting points for such a stack include [Warefulf](https://warewulf.org/), [NixOS](https://nixos.org/), Kubernetes and [SONiC](https://sonicfoundation.dev/).

From a verification perspective, a key requirement is that every unit of allocated compute must be associated with an approved workload and a known software image. Auditors must then be able to inspect which workloads are running on any given computer, what resources have been assigned to those workloads, which processes are executing them and compare all of this with the activity actually observed on hosts and GPUs.

The resource management stack must also handle imaging and re-imaging of machines, including the auditor-requested re-imaging described below, so that regularly restoring nodes to approved baseline images becomes a routine part of daily data center operations.

### **2\. Frontier Inference Stack**

This is the part of the stack that serves inference requests using a set of approved open model weights that has been mutually agreed on by the parties. It includes every piece of software that is required for serving inference, including operating system builds, the interfaces for receiving requests and returning responses, model loading, tokenization, GPU execution kernels, request batching, support for distributed inference across multiple GPUs or machines and management of the KV cache and all other supporting tools. The goal is a high quality production inference stack that retains ordinary inference optimizations while making their implementation directly available for mutual review. Starting points for such a stack could include projects like [NixOS](https://nixos.org/) and [vLLM](https://vllm.ai/) or [SGLang](https://github.com/sgl-project/sglang).

An important requirement is that the inference stack must not provide a route for introducing software onto compute resources that has not been jointly approved. For example, any mechanism for loading custom kernels, plugins or model-specific code would need to be restricted to approved components, rather than allowing the operator to execute arbitrary outside software under the label of inference. Support for other permitted workloads would similarly need to be explicitly included in the shared stack. As described in the compliance section below, the inference software would also be instrumented to report its version, the hashes of the model weights it is serving and summaries of its workload. These reports would not be treated as sufficient evidence on their own, but would give auditors a concrete account of what each machine is supposed to be doing that they can check against their own observations.

### **3\. Frontier Training Stack**

Open Co-Audit enables [pacing the frontier](https://darioamodei.com/post/we-must-pace-the-frontier), not just a slowdown or pause in frontier training, and as such, it’s important that training of new frontier models can be approved and executed by treaty parties and verified by the technical verification solution. We discuss training in more detail in the “Approved Training Runs Under Open Co-Audit” section below. However, the main thing we note here is that treaty parties must agree on a software stack for approved training and that the software stack for training must be open source (similar to the software stack for approved inference). Unlike the software stack for training however, data used for training does not have to be made open and could be (optionally) encrypted in transit and at rest similar to the end-user prompt and response data processed as part of inference requests.

### **4\. Security and Compliance**

These are cybersecurity tools, the purpose of which is to:  
  
(a) Maintain a high security baseline for the compute facility.

(b) Make any deviation from the approved inference stack tamper-evident.  
  
(c) Make detailed logging and reporting on data center operations available to external stakeholders.

The inference and training stacks are what the data center runs and the security and compliance stack is what ensures the security of the system and that auditors can enforce compliance. At a minimum we expect it to include bit-exact reproducible build pipelines, so that each party can independently compile the approved stack from source and confirm that the binaries on every machine match the agreed hashes; process and binary allowlisting that flags any running code not on the approved list; storage inspection tools for detecting hidden or unaccounted-for partitions, encrypted volumes and unallocated space containing data; GPU, host and network telemetry that surfaces resource consumption inconsistent with inference (e.g. sustained collective communication patterns characteristic of gradient synchronization); firmware and boot integrity checks for GPUs, NICs, BMCs and switches; and tamper-evident, hash-chained evidence logs that auditors can sign and export over their low-bandwidth channel. Because a single set of security and compliance software will be approved for all parties, the incentives are aligned among all parties to cooperate in developing the most robust and comprehensive set of tools possible to ensure compliance with treaty terms.

Additionally, an important consequence of the inference and training stacks themselves being open is that much of this tooling can be directly integrated and need not work from the outside in. Because all parties control the source of the inference software, it can be instrumented to emit its own telemetry by design – for instance, every inference server can continuously enforce the integrity of its weights using solutions like [Modelwrap](https://github.com/tinfoilsh/modelwrap) which check every piece of data read from the disk against a fingerprint of the approved weights[^emxufiuueo]. The version of the stack that is running and a summary of its recent workload can be checked by the compliance stack for consistency against what auditors observe directly on the machine. This degree of cooperation between the workload and the verifier is not available to designs that must treat the operator's software as a black box.

## Each Party Must Forward-Deploy Auditors In Each Other’s Compute Facilities

According to the verification solution protocol, each treaty party would forward-deploy IT staff into the other party’s compute facilities to function as on-site auditors. While a full discussion of the auditing protocols and constraints are beyond the scope of this document, the important thing from a high level is that auditors will be expected to have essentially total access to all hardware and software systems inside compute facilities, subject only to the following constraints:

### **Auditor Constraints**

1.  **Read Only Access** – auditors are permitted unlimited read-only access to all hardware and software systems within the compute facility and have permission to proactively investigate any system at any time to ensure compliance. End user inference data (e.g. prompts and responses) will be encrypted in transit and at rest except when being processed by the inference stack, so that in general, auditors will not be able to access their contents in plaintext[^skdvv771e8].
2.  **Encryption Keys Are Exempt** – the only part of the system that Auditors will not have read access to is an enclave containing secrets used by specific software processes to encrypt and decrypt inference traffic and other sensitive end-user data. This enclave may for example include hardware-encrypted storage and a trusted execution environment, which auditors will not have physical access to.
3.  **Bandwidth-Limited Reporting Channel** – auditors will be given a bandwidth-gated solution for long-term storage of evidence data and configuration files for – e.g. on small physical drives or low-bandwidth external connection – but in general will not be expected to have access to a high-bandwidth network connection with external access that is not controlled by the party operating the data center. The compute facility operator will have full read access to any storage devices or external connections used by the auditors, as well as rights to review the contents before any data is removed from the facility. The goal of this constraint is to prevent exfiltration of a significant quantity of end user data.
4.  **Approved Software Only** – The only software auditors will be permitted to execute is the open source compliance tooling cooperatively developed and authorized by the treaty participants. This will include cybersecurity-like tools for detecting hidden partitions on hard drives, rogue processes that don’t match the approved software list, unexplained resource consumption by GPUs, etc.
5.  **Body/Head-Mount Cameras** – All auditors, as well as ordinary data center staff will be required to wear body cameras and/or head-mounted cameras to record all screens and devices they interact with for all shifts. Body and head-mount camera footage will be archived for at least 1 month+.

A number of additional terms will be included in the protocol to give auditors the tools and provisions required to check for cheating and defection by counterparties. While a full discussion is again beyond the scope of this document, we note that software and hardware inspections and audits are processes with established best practices globally across many industries over many decades. Some example tools for auditors could include:

### **Auditor Tools / Provisions**

1.  **Auditors Present for All Major IT Actions** – According to the protocol, auditors will be required to directly supervise all major IT actions undertaken by the compute facility staff. The goal of this provision is to make unauthorized installation of software or unauthorized system configuration more difficult for compute facility staff attempting to defect from the protocol.
2.  **Random Machine Inspections** – At any time auditors may select any machine for random inspection. The machine must immediately be disconnected from the network and power and the data center operator must assist that auditor in analyzing all aspects of software and hardware on the machine. Destructive analysis of the hardware will be permitted (up to a quota) to ensure that the hardware does not support side channels, hidden storage, or other capabilities that have not been disclosed to auditors. We believe that especially when combined with traditional national intelligence methods, such as spying and secret agents embedded in each country’s IT staff, it will be relatively difficult for either side to high significant hardware capabilities at scale in the face of routine inspections of this sort.
3.  **Hardware Supply Chain Support** – Both treaty parties will be expected to negotiate with key companies in their respective hardware supply chains to completely support the operational protocol by disclosing all key capabilities of the relevant hardware, including advanced accelerators, network components and storage devices. Manufacturer compliance will likely include open-sourcing all relevant firmware and disclosing any hardware backdoors as well as relevant design specifications[^8z1itjjhasw], where non-compliance discovered later will be considered a breach of the treaty’s terms.

## Compute Infrastructure Will be Fully “Wiped” At Initial Solution Deployment and Frequently Re-Imaged to Deter Covert Use


The Open Co-Audit solution protocol requires that only the approved open software stack is run in covered facilities, so the first step at deployment is to bring every covered facility to a known-good baseline. At the beginning of solution deployment all compute infrastructure must be fully wiped and re-imaged from the approved stack under the direct observation of counterparty auditors. Concretely, this means:

*   Securely erasing all node-local storage (boot drives, NVMe scratch) and all shared network storage, so that any training code, checkpoints, optimizer states or datasets that predate the treaty are removed.
*   Re-flashing firmware on GPUs, NICs, BMCs and network switches to treaty-approved versions where the hardware permits it, and recording firmware hashes for every device where it does not.
*   Installing the approved inference stack from reproducible builds whose hashes all parties have independently verified, and re-pulling approved open model weights from a shared, hash-verified repository.
*   Producing a signed inventory of every device, its firmware, its software image and its storage contents, which becomes the reference against which all subsequent audits are compared.

After initial deployment, nodes would be re-imaged on a rolling schedule (e.g. every 1–2 weeks), supplemented by on-demand re-imaging of specific nodes as requested by auditors as well as on-demand re-imaging after an investigation whenever compliance tooling raises a flag. This is cheap in the Open Co-Audit setting precisely because inference is nearly stateless: the only persistent state on an inference node is the open weights, which can be re-pulled in minutes, and the KV cache, which is ephemeral by design[^xypmgve1wgo]. The operator loses essentially nothing of value when a node is wiped.

The same is not true of a covert pre-training run, which is why frequent re-imaging is a meaningful deterrent. Pre-training requires persistent state – a training codebase, data shards, checkpoints and optimizer states – that must survive on the cluster for weeks or months. Every re-image destroys whatever covert state lives on the affected nodes and forces a defecting operator to re-install training software and re-stage checkpoints, each of which is an additional action that must be hidden from on-site auditors and process monitors. Random node selection prevents the operator from scheduling covert work around the wipe cycle. We note two limitations. Shared storage cannot be wiped as frequently as compute nodes without operational disruption, so the compliance tooling for inventorying and hashing its contents is load-bearing there. And re-imaging does not on its own address firmware-level persistence, which is why we treat it as one layer in a defense-in-depth approach rather than a standalone guarantee.

## Security Expectations for Privacy of End User Data

The expectation of this design is not to ensure that end user data can be 100% protected from access and exfiltration by forward-deployed auditors or other types of access by the other party. Instead, the security expectation is that the design and protocol will be able to provide a sufficient deterrent to prevent the exfiltration of a large quantity of such data in plaintext, where the exact definition of “large quantity” remains TBD depending upon specific implementation details of the open source software stack as well as the number of human auditors deployed per compute facility.

It should be clear that this level of data security is not sufficient for the most privacy-sensitive tier of end-users like military, national intelligence, government and industry data containing high-value trade secrets. For all other users however, we argue that this level of data security should be sufficient in a treaty context, particularly in the context of treaty parties who deploy Open Co-Audit because they are facing catastrophic global risks.

To address the security needs of the most privacy-sensitive users, we propose two alternatives:

  

1.  Following other similar proposals, the most straightforward way to address this is to say that each party to the treaty will be able to carve out an “exempted” X% of compute (e.g. X = 1%) that is simply not covered by the technical verification solution and where the treaty party can run inference in complete privacy without the presence of auditors.
2.  A second option for how to address this concern is through the use of TEEs. Since the auditors may be unlikely to have sufficient physical access or executable access to compromise TEEs physically located in the data center (and developed by the supply chain of the data center owner’s country), one possibility is to run the entire inference process for privacy-sensitive end-users using end-to-end encryption rooted in a TEE, along with using keys possessed only by the end user to encrypt data-in-transit. There are some drawbacks to this, the main one being that the maximum model size that can be run inside a TEE tends to lag at least 6-12 months behind the frontier. Another more serious drawback is that if the compute operator is allowed to use a TEE developed by a hardware manufacturer it controls, then the attestations cannot be naively trusted by auditors from the other party due to supply chain attacks. Possible solutions to this include using only TEEs manufactured by treaty counterparties inside each facility, or TEEs cooperatively manufactured by treaty parties or third parties through an open process. More research is needed to assess the real-world viability of using TEEs to provide an additional layer of data security as a part of this design.

  

We believe that option (1) is the clearest default here, and if the compute percentage set aside for such private use was not too high (e.g. 1%) it would not substantially detract from the guarantees provided by the design in most cases[^q4qymzxtcl]. An additional option could be to combine (1) and (2) to offer a 3-tier system of privacy-preserving security.

  

# Approved Training Runs Under Open Co-Audit

Up to this point in this design brief, we have mainly focused on how Open Co-Audit enables auditors to detect unauthorized training runs. However, given that this is a technical verification solution to enable pacing and not just a pause in AI development, we now turn to the question of how approved training runs can be approved and verified by the design.

## Training Runs Must be Declared and Carried Out Using the Open Source Stack

Any new training run must be declared in advance and approved by all treaty parties. Once approved, the training can then be scheduled at designated compute facilities and monitored by the auditors embedded there. The training must be carried out entirely on the open source software stack approved by the treaty parties and is expected to be monitored by auditors using the compliance software stack. As part of this princess, certain safety constraints – e.g. limitations on the types of data allowed to be used in training, or other guardrails such as evals that must be passed before release – may be enforced by the software stack. The output of this approved training process will result in a new open model that one or more treaty parties may be authorized in their compute facilities, subject agreement from the other parties.

## Enforcing Capability Gaps Between Treaty Parties

One potential concern with allowing the training of new open weight frontier models using the process described above, is that if one party trains a new model that is equal or greater to the current best frontier model in capability, then if one or more parties defects from the treaty, or the treaty breaks down, then this may reduce or eliminate much of the capability gap that existed between the parties prior to the treaty. This concern presents a serious instability risk for any treaty and we propose several possible mitigations and mitigating factors below.

  

### **1\. Treaty Parties Will Prefer Models They Trained Themselves for Both Behavior and Security Reasons**

While model capability is an extremely important factor in deciding which model to use, there are other key factors besides capability that may play into a nation state’s decision to adopt a model, or not. One example is “behavioral” considerations, [such as censorship](https://pmc.ncbi.nlm.nih.gov/articles/PMC12910507/) (or lack of censorship) in model output. An even more important factor is model security. Any treaty party defecting from a treaty with the intent to use a model trained by the other party for high-stakes work, will face concerns related to [model and data poisoning](https://www.anthropic.com/research/small-samples-poison) which may have been introduced by the treaty counterparty to limit the effectiveness in such a scenario. To be clear, we don’t believe that this factor alone would be sufficient to prevent a treaty party from deriving significant value from a counterparty’s model in a defection scenario (and therefore we do not consider it load-bearing for Open Co-Audit as a verification solution) but it may provide a deterrent to any defecting party realizing the full capability of any model weights they obtain, particular for high-stakes use cases like military and national intelligence.

  

### **2\. Economic Sanctions and Other Traditional Diplomatic Measures**

While economic sanctions and other traditional diplomatic measures might carry little weight in a bilateral agreement, in a multinational agreement where any one party represents significantly less than 50% of the total economic strength of all of the parties together, a commitment between all treaty parties to enforce coordinated economic sanctions or other diplomatic consequences on any treaty defector may offer significant mitigation potential.

  

### **3\. Treaty Parties May Agree to Allow Training of Closed Models Beyond the Current Frontier to Set Aside as a Deterrent**

If treaty parties consider the risk of defection as described in the previous section to be too high, a more aggressive mitigation strategy is for each treaty party to set aside a quantity of unaudited compute to be used to train a new model X months beyond the frontier that that party is currently approved to train an open model for. The idea is that this closed model would be set aside in secure storage to serve as a deterrent in the case that a party approved only for a less-capable model decides to defect. If a defection occurs, the party approved for a more capable model can deploy their more capable closed weight model once the treaty counterparties’ auditors have been removed from compute facilities and the end result is that they will still have a lead in capabilities. Additionally, the compute used to train this model would not go to waste, since when the treaty parties are ready to move forward with approving a new capability frontier, they would simply train a new set of closed-weight frontier models and then open source the currently set-aside weights as the new approved open frontier.

This approach does come with drawbacks. Specifically, it may be hard to size exactly the right amount of compute to set aside for training a new model at a given capability level. Additionally, because the compute would be entirely unsupervised, the treaty parties would lose (for the training compute) the comprehensive safety benefits that come with having a very high level of visibility into how the compute is used. For instance, it’s possible that a defector may attempt to use this unmonitored compute in some way that is much more risky than ordinary LLM pre-training, for example in pursuit of [automating AI R&D in a way that could lead to a rapid intelligence explosion](https://arxiv.org/pdf/2609.36054).

While none of the above mitigation strategies offers an entirely risk-free solution for the risk of treaty parties defecting and using the most advanced weights (where maintaining a capability gap is desired as part of the treaty terms), it does at least provide a set of deterrents treaty parties can build on to significantly disincentivize such defections.

  

# Advantages of Open Co-Audit

Open Co-Audit offers the following key advantages as a solution for workload classification.

## Straightforward and Rapid Deployment

Perhaps the biggest advantage of Co-Audit is that it requires no major hardware to be deployed and no open research problems to be solved. The prerequisite for deployment that is likely to be the most difficult to achieve is for the parties to agree on an open source software stack for general data center operations and for approved AI workloads. However luckily much of the data center operations stack is already open source (e.g. Linux and Kubernetes). The other biggest blocker is likely to be hiring and deploying many thousands of IT auditors internationally into the counterparties’ data centers. But this is nonetheless a relatively well-understood staffing problem that can be solved through a combination of fast-tracked funding and project management.

These deployment prerequisites and requirements contrast starkly with other designs the technical verification ecosystem has explored so far. For example, network tap-based designs require developing, testing and securing and manufacturing at scale new hardware devices that are not commercially available for purchase today. ZKP-based solutions involve solving unsolved problems in resource accounting, scaling out existing solutions and translating theoretical results and POCs into production ready code and testing it robustly. Pod-based solutions (and other hardware-based solutions) involve extensive network reconfiguration and face difficult challenges around how to physically secure both compute facilities and verification hardware at scale under complex and adversarial conditions.

By comparison, we believe that the Open Co-Audit design can be deployed relatively quickly, especially if the open source software stack is cooperatively developed and agreed upon in advance by treaty parties. Additionally, large numbers of human candidates for the IT auditor role can be short-listed in advance and rapid training programs and operational protocols developed now. We intend to include a more detailed deployment plan including milestones and estimated timeline in a future version of this document.

## No Performance Penalties for Inference

Another advantage of Open Co-Audit is that once it is deployed – in principle at least – it will allow compute facilities to continue to serve inference at very close to 100% of their previous capacity without significant performance penalties. The design also places no significant constraints on network topology by default and does not require any redesign of key hardware and network components like the KV cache, load balancers, data storage and so on. By contrast, most other technical verification designs impose either performance penalties (ZKP + resource exhaustion) or require reconfiguration of the network and introduction of new network components (proof of compartmentalization, network taps with recomputation).

For example, leading ZKP + resource exhaustion approaches are likely to come with performance penalties based on the costs of generating the commitments and proofs as well as the overhead associated with the [“Proof of Useful Work”](https://arxiv.org/abs/2504.09971) used to show that they have filled up all slack compute. This class of designs has the additional drawback that all compute must be run at 100% capacity all of the time, which introduces more long-term performance impacts and costs.

## Precise Workload Classification

One of the biggest advantages of this design compared with some other designs the ecosystem has explored – like [Proof of Compartmentalization](https://openreview.net/pdf?id=ajrtHuFw2S) – is that it enables the workload to be classified to a very high level of precision. This is because auditors and their compliance software will have direct visibility into every process running on every single machine, including the source code. No other proposal that we are aware of offers this level of introspection into the workload detail. By comparison, solutions like Compartmentalization offer a more coarse-grained view – meaning that they provide guarantees only about certain high-level attributes of the workload (e.g. memory and network bandwidth usage) versus being able to identify an exact open source binary that is being run.

[Network tap-based designs](https://openreview.net/forum?id=qtgG5HZSsk) provide an intermediate level of visibility into certain key qualities of the workload (i.e. that it can be recomputed without any previous context beyond the prompt in a fixed-size container) but still don’t tell us *precisely* what the workload is down to a binary or source code level. [ZKP-based approaches](https://cdn.jsdelivr.net/gh/JamesPetrie/VerInf@main/paper.pdf) come the closest to the level of precision offered by this design, but are still (by design) opaque around certain technical details of the workload and are in principle vulnerable to future compromises of key cryptographic primitives, which might allow an adversarial operator to present one type of workload as an entirely different type of workload without detection[^n11nx4eqwd].

It’s also worth noting that Open Co-Audit offers the additional prospect of straightforwardly and efficiently enforcing that [inference classifiers](https://arxiv.org/abs/2601.04603) are run on the prompts and responses themselves to prevent certain types of inference workloads from being executed. This could in principle be used to limit the treaty parties’ use of inference for algorithmic progress, or dangerous synthetic biology research, for example, which would be useful and important claims beyond merely classifying workloads as training versus inference. Many of the other verification solutions explored by the ecosystem such as proof of compartmentalization and network tap / recomputation based approaches cannot support inference classification of this sort. And while ZKP-based approaches can do classification if the classification algorithm can be translated into a deterministic circuit and all of the necessary inputs can be incorporated into the proof, in practice it may prove difficult to do this if we wish for the algorithm to include inputs about the user’s past prompt history, organizational affiliation, or the option to do more open-ended analyses of prompt content before deciding whether it should be allowed.

## Open Co-Audit Motivates Ongoing Cooperative Development of Frontier AI Security and Verification Solutions Between Treaty Parties

Beyond its direct benefits related to an immediate pacing agreement, Open Co-Audit would require treaty parties like the US, China and others to cooperate at scale on the development and maintenance of a frontier inference and verification stack that is open, secure and mutually verifiable. In practice, the parties would need ongoing arrangements for reviewing changes, investigating security vulnerabilities, agreeing on compliance procedures and responding to incidents discovered by their forward-deployed auditors. The result would be a shared technical project supported by teams on all sides with experience working together on the concrete problems of operating and verifying frontier AI infrastructure.

*We believe that this could have significant value beyond the immediate benefits of a pacing treaty.* The same organizational relationships and technical infrastructure could provide a starting point for developing stronger privacy protections, introducing additional verification mechanisms or adapting the protocol to new challenges as AI capabilities continue to advance. None of this does away with the need for adversarial security assumptions, and the verification guarantees should not depend on goodwill between the participants. But it would establish a practical foundation for further long-term cooperation. Rather than having to create a new process from scratch whenever a shared technical problem arises, the parties would already have a jointly maintained stack, established channels for technical review and teams accustomed to testing and deploying improvements together.

  

# Optional Extensions and Add-Ons

While the basic version of Open Co-Audit described in this document already offers reliable workload classification (assuming that human auditors and/or compliance tooling included as part of the open software stack can make treaty defection tamper-evident) we envision several extensions and add-ons to the design could help add additional robustness through a “defense-in-depth” style approach.

## Compartmentalization

While time-consuming to implement in practice, reorganizing compute resources into “pods” where the east-west network uplinks are either physically removed entirely, or locked in some way would be an excellent additional layer that could be rolled out in a second phase once the main design was deployed and operations have stabilized. Specifically, physically removing the east-west uplinks makes it so that even if data center operators can manage to install covert training software and hide it from the process monitors, it will be difficult for a standard pre-training run to efficiently utilize the cluster based on physical network constraints. Another nice feature of this retrofit is that it has no single point of failure – even if the operators manage to restore a single one of the east-west uplinks, that just makes one more pod available for pre-training, leaving the remaining pods still unusable.

  

# Conclusion

Open Co-Audit is a technical verification design for workload classification which aims to provide a solution that can be deployable quickly to support an international treaty around pacing the frontier AI in “scramble” scenarios where there is a genuine concern that a loss of control or major AI catastrophe is possible. In exchange for giving up private model weights, treaty parties gain exact workload classification of close to 100% of workloads, zero performance penalties on inference and a deployment path measured in months rather than years built on technologies that exist today and a staffing effort that is large but well-understood. The design also places significant weight on the integrity and competence of many thousands of forward-deployed human auditors. Nonetheless, in true near-term “scramble” scenarios, we believe these costs may well prove to be acceptable given the low technical uncertainty and fast time-to-deployment and the fact that the solution can robustly classify workloads while enabling inference to continue to be served without performance penalties.

  

[^0gv1tymu311l]: In this context, by “classify” we mean to be able to discern one type of workload from another, for example discerning approved inference, or other approved workloads, from training, or other workloads forbidden by a treaty or international agreement. 

[^0gnh94fb1gt]: By a “more flexible stance” we do not mean that this design does not take end-user data privacy seriously or that the design does not still provide a high degree of data privacy. Data privacy is clearly a central concern for any software system which is integrated into real world businesses and government processes. What we mean is that because of the presence of human auditors from treaty counterparties inside data centers, in some rare cases some small percentage of user data may be at a greater risk of access by auditors who act maliciously in non-compliance with the treaty. We believe that this additional risk is insignificant for the vast majority of end-user data and that state actors could likely access much of this data in any case, and our design offers several possible mitigations to increase the security of the most sensitive types of end-user data, which are detailed in the “Security Expectations for Privacy of End User Data” section below. 

[^h5w3txdt5pc]: Key contributions: this paper is not the first to introduce the idea of human auditors alongside an open model weight restriction. Specifically, we have seen this idea referenced at least in privately shared work by James Petrie and Yannick Mühlhäuser. And some work by Aaron Scher and Lisa Thiergart has explored similar ideas. However it is the first paper we are aware of to elaborate this idea and couple it with the idea of a restriction to an entire software stack that is cooperatively developed between treaty parties, along with providing additional important implementation details (e.g. the auditor-restricted encryption key enclave and bandwidth-limited reporting). In general, our primary goal with this paper is to offer a more engineering-oriented technical design document which puts together existing ideas and components into a sufficiently detailed specification that a proof-of-concept can be implemented and red-teamed, rather than an academic-style paper that contributes major novel insights. 

[^t4k8q39x8nl]: A drawback of this approach is that it would require the US to either open source at least one of its current frontier models (which seems unlikely), or (more likely) for all parties to fall back to older, less-capable, models that are either already available as open weight, or which it would be less risky to open source because they are far behind the frontier. 

[^6aey1ba1953]: An important open question is how to address parts of the software stack closer to the hardware which are currently closed source, like drivers and firmware. One possible solution could be for treaty parties to require hardware manufacturers to open source these software components as a part of the treaty terms. 

[^emxufiuueo]: It is important to note that open research questions remain around how tools like Modelwrap could be used in a robustly secure way in a real-world deployment of Open Co-Audit. Specifically, Modelwrap still depends on hashes and other reports of file contents which are provided by the OS and kernel and which are ultimately mediated by the underlying hardware. Tools like Modelwrap may therefore be subject to supply chain attacks and other attacks based on the compute operator having preferential access and control of the hardware through direct relationships with manufacturers. 

[^skdvv771e8]: The specifics of how to give auditors maximum read access to all systems at the compute facility while also preventing them from accessing significant amounts of end user data in plaintext is not completely specified in this document and we anticipate that addressing the question in detail will be a long-running cooperative engineering effort between the treaty parties. 

[^8z1itjjhasw]: There will be some inevitable tradeoffs around what should be disclosed, given treaty parties’ and hardware manufacturers’ desires to protect trade secrets on one hand and the benefits of transparency to effective auditing on the other. We believe that this set of concerns is likely navigable, but exactly what should and should not be included for disclosure is an area where more research is needed. 

[^xypmgve1wgo]: While it’s true that technically the KV cache is *stateful* we can address this by either moving the KV cache state for a node to a temporary/backup node while a node is being re-imaged, or just request the full context again from long-term storage in cases where the request hits a KV cache that has been re-imaged. This would result in either a small increase in hardware costs or a small/infrequent decrease in performance. 

[^q4qymzxtcl]: We believe there are two reasons why treaty parties would be relatively unlikely to try to use this exempted X% of compute for training, so long as X is small: (1) we assume that treaty parties have actual highly-sensitive workloads that they wish to securely run inference on, which they will want to run on this exempted compute rather than alongside public inference in the main compute facilities and (2) even if they could train a new frontier model using the exempted compute, they would not be able to use that model on rest of the audited compute, so its marginal utility would be much less than it would be in a non-audited regime. 

[^n11nx4eqwd]: Elaborating detailed examples of such attacks is beyond the scope of this high-level design brief. However, for network taps with recomputation, consider a (hypothetical) massively data-parallel approach to training, where each node could process all training data in fully independent batches and then merge the resulting model copies in one step at the end. Given the ability to occasionally exfiltrate small amounts of information (perhaps through steganography) executing a large scale training run using such a hypothetical training process would be possible in principle under a network taps with recomputation regime of verification, but not under Open Co-Audit.



