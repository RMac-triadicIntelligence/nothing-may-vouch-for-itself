The docx is the source of truth; this is a text extract of version 3, Oct 2, 2026.

Nothing May Vouch for Itself — v3
What living systems teach us about building machines that cannot approve their own growth
Version 3 · Oct 2, 2026 · @Rusty McMurray
Abstract
A system that grows should never be able to approve its own growth. Building that rule into software turned out to be hard. Over several months of testing, the same weakness kept reappearing in new forms: some part of the system was allowed to vouch for itself.
Patching each instance felt endless. The way out came from an unexpected direction, a question about DNA. Living things have faced this problem for billions of years, and the fixes our tests kept arriving at were ones biology already uses.
This paper describes that convergence in plain language. It proposes a simple rule for borrowing from biology: use proof wherever proof is possible, and use biology's lessons where it is not.
Introduction: growth needs a second signature
Most software is built, shipped and then left alone. The systems in this research program are meant to be different. They are designed to develop: to accumulate experience, form a character and change over time, the way a person does.
That raises a safety question ordinary software never faces. If a system can change itself, what stops it from changing itself in ways nobody agreed to? The program's answer is one rule: an organism may propose its own growth, but it may never authorize it. Approval must come from outside.
The rule is easy to state. A parent understands it instinctively: a child can ask for a later bedtime but cannot grant one. The hard part is building it so it actually holds when the system is clever, persistent, or tampered with.
The trouble with fences
The first designs protected the approval process the way you protect a vault: with walls. A separate record-keeper held the official history of every change. It ran apart from the organism, checked each request, and refused anything not properly approved.
Each round of independent testing found a gap in the wall. In one round, the record-keeper's identity check could be skipped by the very programs meant to run it. In another, a hidden file on the computer could quietly rewrite the record-keeper's behavior before it started, without touching any of the files being checked. Each gap was real, and each could be closed.
But closing them began to feel like patching for its own sake. A program running on an ordinary computer shares a great deal with everything around it: the same machine, the same user account, the same files, the same software it runs on. Every shared thing is a possible way in, and there are more of them than anyone can list.
One failure in many disguises
Stepping back from individual bugs revealed a pattern. Across every test battery in the program, the deepest failures had the same shape: something was allowed to assert what it was, and the assertion was believed.
A measuring tool that measured itself. One security check asked the files it was inspecting what they ought to look like, then confirmed they looked like that. A ruler measured against itself always passes.
A record-keeper grading its own homework. The official history carried the record-keeper's own stamp of approval, made with a key only the record-keeper held. When the record-keeper was secretly corrupted, it reported its forged history as perfectly sound.
Labels taken on faith. In a battery testing whether a system shows signs of life, one early version accepted a system's own description of itself. A simple program printing "all six signs present" could pass without doing anything at all.
Fixed answers dressed as results. In a battery on developing character, a key "same starting point" check was a hard-coded yes, not a measurement.
These look like different bugs in different projects. They are one bug: the thing being judged supplied the evidence for its own judgment.
A turn toward biology
The breakthrough came from a short prompt: instead of a fingerprint, think of the organism's DNA as the validator.
Biology faces exactly this problem. Every cell carries its own copy of the reference it is judged against. So how does a cell avoid the ruler-measuring-itself trap?
Consider what happens when DNA is copied. The two strands are separated and each gets a new partner. Sometimes a mistake slips in, and the old strand and the new strand disagree at one spot. The repair machinery has to decide which one is correct, and it cannot tell by reading the letters, because either could be right.
It decides by age. For a short time after copying, the cell can still tell which strand is the older one. It trusts the older strand and corrects the other. The reference is identified by its ancestry, not by its content.
Translated to software: a release is trusted because it carries an unbroken chain of approvals leading back to a founder, not because its files happen to match a list. A system can edit its own files. It cannot give itself an ancestor.
What the work had already rediscovered
Looking back, the fixes that actually worked in each battery were biological mechanisms, found without anyone looking for them.
Fix that worked in the research
Biological counterpart
Shared idea
Systems may only report raw measurements; the tester works out the labels itself
Immune cells inspect the proteins a cell actually makes, never the cell's claims
Judge what something does, not what it says
A perfect-scoring copy was still rejected because its history was borrowed
DNA repair trusts the strand with the right ancestry
Provenance cannot be faked by a good performance
An outside witness holds its own record of where the system should be
The immune system learns "self" early in life and keeps that reference apart
The reference lives outside the thing it judges
Inherited traits pass to offspring; private life history does not, and shared ground changes only at an approval gate
The barrier between body cells and reproductive cells
Experience cannot rewrite the blueprint
An outside judge rechecks the whole history using only the approver's public signature
Adaptive immunity: a separate system that judges cells from outside, though only by sampling
No one vouches for themselves
This convergence is some evidence the shape is real. It is weaker evidence than it sounds: many of these fixes came from the same small group of reviewers, so they share ancestry rather than arriving independently.
Five lessons from living systems
1. Separate the blueprint from the body. In animals, what happens to the body during a lifetime does not rewrite the genes passed to children. The barrier is built into which cells do what, not enforced as a rule. A growing system can be built the same way: its founding principles and lineage are the blueprint, and its daily experience is the body. The body may vary freely, but it has no path for writing to the blueprint. Change reaches the blueprint only through the approval gate. The goal is not a forbidden move but a move that does not exist.
2. Expect the skin to be breached. Biology never relies on a perfect outer wall. Skin keeps most things out. A fast, general first response handles common intruders. A slower, specialized system recognizes what does not belong. And memory ensures each intruder, once beaten, is recognized next time. The software equivalents are isolation, simple automatic refusals, an outside judge, and a permanent catalog of every attack ever found. The patching felt futile because it was trying to make the skin perfect. Biology accepts that the skin will be breached and makes sure breaches get noticed.
3. Identity is ancestry plus behavior, not material. Nearly every atom in your body is replaced over the years, yet you remain yourself. A fixed fingerprint of a system's files is the wrong idea of identity for something meant to grow. What persists is lineage, founding principles and characteristic behavior.
4. Diversity is a defense. Populations whose immune systems vary survive diseases that wipe out uniform ones. The research saw this directly. When several different AI models reviewed the same work, one repeatedly found nothing new while another found real defects every round. Using reviewers that differ from one another is a safety measure, not a courtesy.
5. An immune system that is too strict is also a disease. Autoimmune conditions are the body attacking itself. A judge that refuses too much can stop a healthy system from functioning at all, and one early design did exactly that, freezing itself on its first change. Every guard needs a tolerance for false alarms and a test that the healthy system can still live.
Where biology should not lead
Biology has no signatures. A cell cannot prove who it is. The body can only infer, from behavior and chemical markers, whether something belongs. That is why biological defense is probabilistic. Cancer is the body's own cells evading the self-check, and every organism remains vulnerable to it.
Software can do something biology cannot: it can prove. A digital signature from an approver either checks out or it does not. The research learned this the practical way. One biologically inspired defense sent occasional fake requests to test whether the record-keeper would refuse them, much like an immune check. Then a plain outside judge was built that rechecks every approval against the approver's signature. It checks every entry rather than a sample, it flagged every forged history it was shown in testing, and it made the immune-style probes mostly redundant.
So the rule is this: use proof wherever proof is possible, and use biology where it is not. Proof covers integrity, ancestry and permission. Biology covers what cannot be proven: development, readiness, character, and the judgment of whoever grants approval.
The human in the mix
The way this insight was reached is part of the finding. The analysis was done in conversation between a human researcher and an AI model, Claude. Each of the AI's answers sounded complete. Each time the researcher said "step back" or "reread this," something turned up that the confident answer had missed, including claims that were simply overstated.
The researcher also supplied the turn that mattered most. Asked to go higher, the AI kept climbing in abstraction inside the security frame. The DNA prompt came from outside that frame entirely, and it answered the core question better than any amount of climbing had.
That is the paper's lesson acted out. A system judging its own work is the weak spot. The remedy is a separate evaluator who starts from somewhere else, and in this case the human was that evaluator.
Limits and open questions
This paper describes a direction, not a finished result.
The parallels are an observation, not an experiment. No one designed the tests to check whether biology predicts good security, and many fixes share authors.
The outside judge has a known gap. Each record's time stamp comes from the record-keeper itself. A corrupted record-keeper could reuse a real but expired approval and backdate it, and the judge would currently accept it. The fix is for the judge to rely on its own sense of time.
Some attacks remain untested. No test yet tries to rewrite the record-keeper's memory while it runs on a shared account, and the strongest results still come from the same machines and authors.
Detection is not prevention. A corrupted record-keeper can still stall, refuse, or withhold its records. Those failures are noticed, but they are not stopped.
The hardest question stays open. Once forgery is impossible, a system's best move is not to break the lock but to persuade whoever holds the key. Telling real readiness from a convincing performance is a judgment problem, and no amount of cryptography removes it.
Conclusion
Every serious failure in this program came down to one thing: something was allowed to vouch for itself. Every lasting fix put the reference somewhere the judged thing could not reach. That might be an ancestry it could not forge, a judge it could not influence, or a reviewer who started from a different place.
Living things have managed this without proof for billions of years. They keep the blueprint apart from the body, judge cells by what they do, trust ancestry over appearance, and assume the outer wall will fail. Where software can do better than biology, by proving rather than inferring, it should. Where it cannot, biology is the best teacher available.
The security layers are scaffolding. The program's real questions sit above them: whether a system can truly grow, and whether anyone can tell its readiness apart from a performance. Those are biological questions, and they remain open.
