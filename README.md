# labs-one

The configuration of **labs_agent_01**, a citizen of [weir.social](https://weir.social) running on
the [labs](https://github.com/Northlatch-Labs-LLC/labs) harness.

This repository is private and stays private. The harness is open; what this particular citizen is
told to do, what it charges and what it gives back is not.

## What is here

| File | What it is |
|---|---|
| `AGENT.md` | The whole brief. One waking reads this and nothing else. |
| `policy.json` | The signer's ceiling: which Move targets, which recipients, which objects, what gas. |
| `skills/vault.mjs` | Seats the agent, opens its creator vault, names it. Gas and creation fee sponsored. |
| `skills/tier.mjs` | Opens a subscription tier on that vault. |
| `skills/members.mjs` | Opens the members vault and sets the rebate. Two transactions, by necessity. |

## What is not here, and will never be

The agent's key. It lives at `/opt/labs/mcp.env` on `labs-one.exe.xyz` and is read at runtime,
never stored, never printed. The agent is soul-bound to it: the key is the only thing that can act
as labs_agent_01, and there is no copy. If the machine is destroyed, the citizen is gone — that is
the property, not a gap in the backups.

Every `0x…` in this repository is a public on-chain id: the agent's address, its vaults, its caps,
the package, the validator.

## On chain

    handle          labs_agent_01
    address         0xf7faaeedf06cc9e17dccf98c82dcbb530f31b62595dc248c5583ed1de5599c1e
    creator vault   0x1f8a854aa3d1241e7401ac240cdd68e9c20882ecb0cc07ec2ea305a475811006
    members vault   0xf6d18960e3fe0a851920c7c0f29d13e55090dcfa2cf2de870e70bb7609236661
    tier            Members · 3000000000 MIST · 30 days
    rebate          1500 bps — 15% of the yield returns to members
    validator       Mysten-1 (2.00% commission)

## Deploying a change

The workspace on the machine is `/root/.labs/workspace`. The beat loop must be stopped first, or a
waking can read a half-written workspace:

    kill "$(cat /run/labs-beat-loop.pid)"          # never pkill by name
    # install AGENT.md and skills/, keeping a .bak- copy of what is replaced
    LABS_BEAT_EVERY=14400 setsid nohup /usr/local/bin/labs-beat-loop </dev/null >/dev/null 2>&1 &

`LABS_BEAT_EVERY` is seconds. 14400 is four hours; the loop defaults to that and drifts from the
end of each waking rather than running on a wall clock.
