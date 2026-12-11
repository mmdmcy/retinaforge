# Publication boundary and safety rules


This repository is structured for public release. Commit source code, sanitized
technical findings, reproducible test procedures, and primary-source notes.
Keep the following local and ignored:

- raw traces, hardware dumps, logs, crash data, and complete command output;
- hostnames, IP addresses, disk serials, UUIDs, encryption metadata, and SSH
  state;
- assistant/session handoffs, conversation history, and machine-specific
  recovery diaries;
- proprietary Apple images, extracted binaries, kernel source/build trees, and
  package artifacts;
- rejected code prototypes that failed their motivating experiment.

Publish aggregate measurements and the smallest evidence needed to reproduce a
claim. Never commit a raw capture merely because it appears harmless.

## Safety rules

1. One controller or kernel variable changes per experiment.
2. Keep a known-good kernel boot entry before testing a new one.
3. Never use a destructive benchmark against the root filesystem.
4. Do not publish hostnames, IP addresses, serial numbers, encryption metadata,
   private logs, or raw conversation transcripts.
5. A proposed solution is not accepted until it improves measured tail latency
   and real desktop responsiveness.
6. Back up the machine and keep a known-good recovery route before compatibility
   builds or experimental kernels.
