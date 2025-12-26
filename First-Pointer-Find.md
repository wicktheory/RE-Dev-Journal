# Found Player health pointer

**Date:** December 26, 2024
**Game:** Assault Cube

This is my first ever approach at game hacking / reverse engineering.  This is all done for educational experience and not done in any online servers.

## Tools used

1. Cheat engine

## What I Did

1. Found health address in memory
2. Checked what had access - found EDI + EC = health
3. Verified EDI was base player (saw XYZ floats)
4. Created pointer scan with pointer maps
5. Reloaded game, did another scan, compared results
6. Got ~100 pointers, picked simplest one (no offsets)
7. Verified it works after restart by seeing if adding EC offset pointed to health

## The Pointer

- Base: "ac_client.exe"+0017E0A8
- Offset to health: +EC

## Notes

- Works after game restart ✓
- Still need to test more sessions
- Very open to criticism and suggestion
