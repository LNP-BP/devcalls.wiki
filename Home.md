# Welcome to the devcalls wiki!

### Forthcoming devcall agenda:

Date   | Call type | Topic
-----: | --------- | -------------
17 Mar | Community | Playing with RGB20 assets: wallet, issuance and explorer updates. Issuer identity management discussion. Q&A session
24 Mar | Core dev  | Designing RGB identity & decentralized naming schemata
31 Mar | Community | Demos: secondary issuance of RGB20 assets; burning. NFT (RGB21) and identity (RGB22, 24) basics
7 Apr  | Core dev  | Changes to RGB LN. Bifrost protocol design. Issuer meta-info management
14 Apr | Community | LN & Bifrost workflows demo. LN Q&A session

Backlog (WIPs to cover on the future calls once the topic is ready):
- Progress in Internet2 protocol design and software stack (community)
- LNP/BP Association: projects overview, roadmaps, membership, funding (community)
- Storm basics: simple prepaid data storage over LN (community, core devs)
- DEX protocol design (core devs)
- RGB/DLC/LN integration (core devs)
- Presenting Citadel web developer kit for RGB+LN+Taproot integration (community, demo by Pandora Core)
- Taproot in rust-bitcoin, RGB & LN (core devs)
- RGB technical internals parts IV-IX (core devs)

If you develop software using RGB or other LNP/BP technology and have something to discuss or present (do a demo of it) - please contact @dr_ukolova on Telegram directly or on @rgbtelegram group and we will add you to the agenda


***


### Historical devcall agenda:

Date   | Topic                                                                                                                | Materials 
-----: | -------------------------------------------------------------------------------------------------------------------- | --------  
2021   |
10 Mar | Double consignments updates. <br> Disclosures https://github.com/rgb-org/rgb-core/pull/26. <br> Multiple asset transfers https://github.com/rgb-org/rgb-node/pull/148. <br> Revealed-merge procedure https://github.com/rgb-org/rgb-core/pull/23. <br> Command-line tools: PSBT, RGB, Invoice.                                                                                                           | [Audio](https://github.com/LNP-BP/devcalls/commit/9461b920001b7e07ea8c562f28815909fd75e892)
3 Mar  | 🔥 **MyCitadel Wallet Beta release** <br> <br> Components of the wallet: <br> 1. Citadel Node - https://github.com/mycitadel/mycitadel-node <br> 2. MyCitadel UI - https://github.com/mycitadel/mycitadel-swiftui <br> 3. RGB Core library - https://github.com/rgb-org/rgb-core <br> 4. RGB Node - https://github.com/rgb-org/rgb-node <br> 5. LNP Core Library - https://github.com/LNP-BP/lnp-core <br> 6. LNP Node - https://github.com/LNP-BP/lnp-node <br> 7. Descriptor wallet  - https://github.com/LNP-BP/descriptor-wallet <br> <br> Other links from the call: <br> * Universal Invoices: [Video](https://www.youtube.com/watch?v=R1QudCywRGk&ab_channel=LNPBPStandardsAssociation), [Slides](https://github.com/LNP-BP/FAQ/blob/master/Presentation%20slides/Universal%20LNP-BP%20invoices.pdf) <br> * Bitcoin Pro asset issuance tool - https://github.com/pandoracore/bitcoin-pro                                                                                    | [Audio](https://github.com/LNP-BP/devcalls/commit/57bb05bd8c1e3b4f2f39b2d25b79aa0273d88045) <br> Video [WIP]
24 Feb | Development updates from @dr-orlovsky <br> Recap on transition mutability refactoring on the previous week <br> Review of quality assurance issues from https://github.com/orgs/rgb-org/projects/11 <br> Priorities for further development process <br> Developer Q&A <br> Update Stash merge logic to account for previously known transition data. [Ref PR](https://github.com/rgb-org/rgb-node/pull/137#issue-579380172) | [Audio](https://github.com/LNP-BP/devcalls/commit/0d0d1ed6d1955c2beb33ef249500e13430bd1973)
17 Feb | RGB NFT Q&A <br> RGB Q&A <br> 🔥 **Demo of Citadel Node CLI**                                                         | [Audio](https://github.com/LNP-BP/devcalls/commit/36f7962e18d53ac0be88b4a88af10449206b89f7) <br> [Video](https://youtu.be/d0MjmcCmegs)
10 Feb | RGB QA session <br> Wallet integration <br> Wallet demo <br> Documentation                                            | [Audio](https://github.com/LNP-BP/devcalls/commit/b14abf192fb3a33b294091c6c53ddd2d7748acc4)   
3 Feb  | Brief demo of RGB working with real-life software ([Bitcoin Pro](https://github.com/pandoracore/bitcoin-pro) and [MyCitadel wallet](https://github.com/mycitadel/mycitadel-swiftui) by [Pandora Core](https://github.com/pandoracore/)) <br> Proposal to create standards that would cover the ways to visually represent the client-side functionality that is not a part of Core RGB Library and protocol <br> Overall technical update <br> [RGB workflow diagram](https://github.com/rgb-org/FAQ/discussions/1) <br> [Android bounty bug](https://github.com/rgb-org/rgb-sdk/issues/51) | [Audio](https://github.com/LNP-BP/devcalls/commit/c30f6f4bb897b62f039f266336a8fa5cf7bd4579)
27 Jan | Presentation on 🔥 **RGB Wallets integration**: <br> - diagrams explaining how the wallet part of the business logic, storage etc. should be done in order to use RGB SDK; <br> - PSBT structure required for RGB work with hardware wallet <br> - universal invoices updates <br> - use of Bech32 encodings in RGB & LNP/BP tech stack.                                                                                                    | [Audio](https://github.com/LNP-BP/devcalls/commit/68a773c7c61ad97182a5398e9bb460b717b090eb) <br> [Video](https://www.youtube.com/playlist?list=PLG6aOZYXJo-_N2BA-v2MRKoo2u7erJ7SP) <br> [Slides](https://github.com/LNP-BP/FAQ/blob/master/Presentation%20slides/RGB%20Wallet%20Perspective%20-%202021Q1.pdf)
20 Jan | Dev updates and future roadmap: <br> - updates on related projects: rust-bitcoin & rust-miniscript <br> - updates on refactoring LNP/BP Core Lib and info on new crates (wallet descriptors, RGB Core, LNP Core, Internet2) <br> - moving repositories into project-specific github orgs (RGB-org, Internet2-org) <br> - v0.3.0 release of LNP/BP Core Lib, RGB Core Lib & RGB Node <br> - proposed architecture for mobile wallets using RGB+LNP Node <br> - RGB/LN invoicing protocol: aspects related to mobile payment
13 Jan | 2021 Agenda for LNP/BP Standards Association <br> 🔥 **Presentation of the LNP/BP Core Lib BP module:** [Video](https://youtu.be/l5zs0smOXps),  [Slides](https://github.com/LNP-BP/FAQ/blob/master/Presentation%20slides/LNP:BP%20Core%20Library%20%E2%80%93%20BP%20module.pdf) | [Audio](https://github.com/LNP-BP/devcalls/commit/d40a738bab3d11a90e5b70119b4c473bd753229a)
2020   |









