## Rohan Ramnani

I build systems that put LLMs to work on real problems, and I train policies when
a rule would not hold up.

Most of what I ship gets built by agents running in parallel against a written
spec, so the repos here tend to carry their design docs and plans next to the
code.

### Worth reading

**[rl-gyms](https://github.com/RohanSRamnani/rl-gyms)** PPO written by hand, two
RLGym v2 environments, and an evaluation harness where a trained policy and a
hand-written strategy go through the same seeded gate. The scripted baselines
isolate the two ways a strategy fails, convergence without adaptation and
adaptation without convergence, so a policy that cannot beat both is not earning
its keep.

**[serveside](https://github.com/RohanSRamnani/serveside)** Ordering, kitchen
tickets and payments for independent restaurants. A customer orders, a thermal
printer in the kitchen prints the ticket, Stripe moves the money into the
restaurant's own account. No POS integration and no commission. Next.js, Neon,
Drizzle, Stripe Connect, Inngest, Twilio, Star CloudPRNT.

**[adlc-plugin](https://github.com/RohanSRamnani/adlc-plugin)** A Claude Code
plugin that takes a project from an interview to merged PRs, with agents building
isolated vertical slices in parallel git worktrees and the contracts between
slices settled before anyone writes code.

**[Resurface](https://github.com/RohanSRamnani/Resurface)** iOS. Share anything
into it, get nudged to read it when you have a gap. SwiftUI and SwiftData, three
targets over one App Group store, no accounts and no server.

### Currently

Building an agent harness from the ground up: memory that survives a context
window, and retrieval that knows which part of your world a question belongs to.

A lot of my work is private. Happy to walk through any of it.
