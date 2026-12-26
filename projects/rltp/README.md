# Real Life Trust Protocol

A local-first implementation of the decentralized trust graph on the ToIP stack. Trust is relational: it starts when two people meet and stays with the two of them. Keys live on people's devices, servers only relay encrypted data, everything keeps working offline. Groups exist without a party above them: no owner, no host epoch, no admin role; authority is a signed log every member holds.

**People:** Anton Tranelis (author, [@antontranelis](https://github.com/antontranelis)).

**Try it:** the Web of Trust app (App Store, our F-Droid repository, in the browser at https://web-of-trust.de/app/); the workbench at https://web-of-trust.de/simulator/ (the app on several phones in one browser tab) and one ceremony under the microscope at https://trust-protocol.real-life.org/; the library `@real-life/trust-protocol` on npm; our TSP mediator at `mediator.web-of-trust.de`.

**What we can show at a table:** two phones connect through `shared-connect` and each side issues a DTG VRC, also between the Web of Trust app and Keyring in both directions; messages between the two; a group in the app: founding, inviting, leaving; delivery over TSP through a VTI mediator; the group test bench (20 test cases, no owner, concurrent removals, PCS after a captured device, BeeKEM and MLS through the same key port); a browser tab writing into an OpenVTC Data Room.

**What we cannot show yet:** removal, rule changes and group keys in the shipped app; several devices of one person; a message read by another implementation; a membership statement read outside the group; two parties at two different mediators.

**Where we stand on the common stack.** Wire and carrier: aligned (TSP 1.0, VTI mediator). Documents: aligned framework (Trust Tasks), with one gap in the catalogue, a person-to-person message type, which we propose to fill together. Group keys: alignable toward MLS where implementations meet (experiment E13). Who decides what the group is: here we differ by design and offer it as a profile, not as the model others should adopt. Ceremonies and conformance: aligned, with vectors to contribute.

Specifications, schemas, vectors, conformance runner and the library: https://github.com/real-life-org/trust-protocol. What the library builds of each specification today: [`spec/status.json`](https://github.com/real-life-org/trust-protocol/blob/main/spec/status.json). Test bench: https://github.com/real-life-org/port-experimente.
