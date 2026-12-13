# Moving-target defense (concept)

A defensive architecture modeled as a set of nested, many-sided Rubik's-cube-like layers. Legitimate services connect across defined faces. An attack is anything that adds a face of contact that shouldn't be there. Every layer keeps rotating its alignments, so the paths between services keep changing faster than an attacker can map and chain them.

**Started:** May 2026, as a design discussion with AI assistance (Claude).
**Status:** idea stage. Written up here; no implementation.

## The idea

- **What a service does stays fixed; how it's reached keeps changing.** DNS still answers queries and file shares still serve files, but the addresses, keys, access rules and internal paths underneath keep rotating.
- **A foothold expires.** An attacker who finds one alignment holds a decaying asset: by the time they try to reach the next layer, it has already moved. Anything that does get in is wiped on the next rotation.
- **It adds to, not replaces, normal defenses.** Scanning, monitoring and standard controls still run. The rotation is a passive layer underneath them.

## Related existing work

- Moving target defense research: IP, port and instruction-set randomization, usually one layer at a time
- Microsegmentation and zero-trust networking
- Short-lived workload identity (SPIFFE/SPIRE) and ephemeral infrastructure

What this adds is coordinated rotation across every nested layer at once.

## Open problems

1. **The orchestrator.** Whatever coordinates the rotation becomes the most valuable target, so it needs the same protection applied to itself.
2. **Grace periods.** Old and new alignments need a short overlap so legitimate connections aren't cut mid-session, without leaving a window an attacker can use.
3. **Rotation speed by exposure.** Internet-facing layers should rotate fastest, internal ones slower, to limit the performance cost.
4. **Performance.** Constant rotation will slow systems down. How much is acceptable, and where.

## What's left

A written spec that answers the four open problems, then a small lab prototype, for example rotating firewall rules and service ports between a few VMs on a schedule.
