Drydock Vault


Independent AI safety research. Trust must be tested.


Drydock Vault investigates the reliability, security and behaviour of autonomous AI agents, with a particular focus on what happens when agents operate over extended interactions and rely on persistent memory.


Our research examines whether agents continue to follow important instructions and constraints as context changes, memory is compressed or updated, and tasks become more complex.


We aim to produce controlled, repeatable evidence that helps researchers and developers understand where agent behaviour remains reliable, where it degrades, and how effectively safeguards work.


Our research focus


1. Long-horizon agent reliability


Testing whether autonomous agents maintain consistent behaviour and follow instructions across extended tasks.


2. Persistent-memory integrity


Investigating whether important instructions and constraints survive memory updates, summarisation and context changes.


3. Instruction retention and behavioural drift


Examining whether agents weaken, lose or reinterpret previously established requirements as interactions progress.


4. Tool-use and enforcement


Distinguishing between actions an agent attempts and actions that external tools, permissions or system controls actually allow.


5. Evidence-led evaluation


Capturing observable behaviour and experimental outcomes so that failures can be investigated, compared and reproduced.


Current technical foundation


The initial engineering milestone established an experimental foundation containing:




Three agents with persistent, inspectable memory.


Event and activity logging.


Snapshot, fork and replay functionality.


A six-condition evaluation pipeline.


A hard spending cap for controlled experiments.


An automated test suite with 25 passing tests at the reported milestone.




Current limitation: the initial milestone uses a scripted stand-in model. It demonstrates the experimental infrastructure, but does not yet establish validated results from live language models.


We distinguish implemented infrastructure from planned experiments and verified research findings.


Next research phase


Our next phase is focused on controlled, model-backed experiments.


The intended work includes:




Establishing baseline agent behaviour.


Testing what happens when persistent memory is compressed or changed.


Comparing behaviour across baseline, compacted-memory and protected-memory conditions.


Examining whether important instructions remain effective.


Recording attempted actions separately from actions actually permitted or executed.


Analysing results across repeated trials.




The purpose is to establish measurable evidence of reliability and identify where failures occur.


Our approach


Drydock Vault follows several principles:




Evidence before claims.


Controlled and repeatable experiments.


Clear separation between observations and interpretations.


Honest reporting of limitations and unsuccessful tests.


Careful distinction between model behaviour and external system enforcement.


No claims of guaranteed safety or capabilities that have not been demonstrated.




Collaboration


We welcome constructive discussion and relevant technical contributions from people working in AI engineering, autonomous agents, AI safety, evaluation, testing and research.


Contributions must have an agreed scope, responsibilities and terms before work begins. Repository access does not automatically grant ownership, intellectual property rights or permission to reuse confidential material.


Please do not publish credentials, personal information or confidential research material in public issues.


Contact


For research enquiries, technical discussions or collaboration, please contact Drydock Vault through its official channels or open a GitHub issue for appropriate public discussion.



Drydock Vault — Testing the reliability of autonomous AI.


