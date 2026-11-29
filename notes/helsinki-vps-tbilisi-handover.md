# A Helsinki VPS for a Tbilisi studio: what happens after handover?

Imagine you build a small web application in Tbilisi for a client in Finland. You deliver the code, the client signs off, and the application keeps running on a server that you pay for. Three months later the card expires. Who renews the server? Who has the database backup? Can the client restore the application without asking you to log in on a Saturday?

These are worth settling before you compare hosting prices. A cheap server is only one part of the bill you leave with the client.

## Compare the recurring bill, not just the server

Teams buying European infrastructure from Georgia can choose between local billing and a foreign provider. Here are two examples from public plan pages on 29 November 2026.

| Published offer | Server resources | Displayed monthly price |
| --- | --- | --- |
| [MyServ, Europe](https://myserv.ge/en/vps-servers?location=europe) | 2 CPU, 4 GB RAM, 30 GB NVMe | GEL 50 |
| [Rivervo, Helsinki](https://rivervo.com/ka/vps/locations/helsinki) | 2 shared vCPU, 4 GB RAM, 40 GB NVMe | USD 11.79 |

These are displayed offers, not verified checkout totals or equivalent service packages. MyServ's Europe page does not identify the precise data center. Rivervo's [Georgian pricing page](https://rivervo.com/ka/vps) describes a USD charge with 18% tax included and its Helsinki page offers daily server backups for an additional 20%. At that displayed server price, the extra would be about USD 2.36 a month. Check promotions, renewal price, availability and what backups actually cover before relying on any figure.

MyServ lists payment in lari by Georgian card or bank transfer; its [payment guide](https://myserv.ge/en/help/paying-your-invoice) says an invoice is raised for each order. If the studio needs a local accounting document, confirm the provider can issue the required document. For a foreign service, ask whether the client's own payment method works, what currency is charged and which documents the provider supplies. Do not assume a translated website answers those questions.

## Hand over an account as well as an application

For a self-managed VPS, decide with the client who owns the hosting account and renewal, who controls the domain and recovery access, and who pays for the work when an update fails. Prefer authorized access through separate accounts or keys instead of forwarding a shared administrator password. Record where the client can find the recovery instructions; never put credentials in a handover document.

Run application checks against the agreed user location. A test connection from your Tbilisi office tells you something about your administrative path, not necessarily what a Helsinki visitor experiences. Record the test destination, network and date. Leave room in the budget for real disk use, including database files, logs and temporary space during recovery.

## Prove the backup before signing off

For a Compose application, copying the YAML alone does not carry the database. We published a small [PostgreSQL recovery drill](https://github.com/motsell/compose-migration-lab/blob/2f3e97b5e1684c0e208893f24f2570750da4af8d/README.md) that demonstrates this: a new Compose project starts with an empty database while the original volume still exists. The drill restores an archive into a separate destination volume and checks the three synthetic rows after restarting the destination. It is not a production migration test; run it only in the isolated disposable environment described in the repository.

For the client's own application, agree the recovery test in advance. The checklist should cover the database, uploaded files, configuration without secrets, a secure way to recover necessary secrets separately, and a representative application request. A server snapshot can help, but also decide where a separate recoverable copy belongs and who can access it if the original server or account is unavailable. Consider the client's data-handling requirements before choosing any storage location.

Write these three lines into the handover estimate: the actual renewal amount and backup costs, the person responsible for operations, and the date and result of the last recovery test. If those lines are blank, the hosting cost is not settled yet.

*Disclosure: MOTSELL Engineering sells self-managed VPS services. This article compares published examples, does not certify provider performance or payment eligibility, and was prepared with AI assistance using the cited provider pages and our public synthetic lab.*
