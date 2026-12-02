# Fashion Order Concierge - Voice demo script

Target length: about 9 minutes (guide: 2-10 minutes). Four full phone calls, one per language: English, Spanish, Italian and French. Every call uses order number `abc234` with a different customer email, so the same simple values repeat on camera. Each call follows the same arc as a real conversation: say what you need, give the order number and email, get an answer, ask a policy question, hit something the agent can't do, then say goodbye or ask for a person.

Replies below come from dry runs on AVA v8.0 with these exact customer lines. Wording varies slightly between runs, so read the replies as what to expect, not as exact text.

If you need a shorter video, drop the "optional" lines marked below; that brings it to about 6 minutes.

## 1. Narrated intro (about 35 seconds)

> Customers don't all speak the same language, and they don't all contact you the same way. This agent kit shows one Genesys Cloud Agentic Virtual Agent, built once, serving fashion customers in chat and on voice calls, and answering in the language the customer speaks. There is no separate bot per language. The same agent verifies the customer with an order number and email, reads back what has shipped, tracks each package, cancels orders that haven't shipped, and answers shipping questions from a knowledge source. Cloud Function tools supply the order data, and guardrails keep it in scope. I'm a native Spanish speaker, so you'll also hear how the agent copes with a real accent, especially in English, Italian and French. Let's hear it on four calls: English, Spanish, Italian and French.

## 2. Demo records

All four use order number **A B C two three four** (`abc234`).

| Call | Language | Caller | Email (spoken as) | What the order is | Story |
|---|---|---|---|---|---|
| 1 | English | David Taylor | "David dot Taylor at email dot com" | Processing, not shipped | Cancels it, learns why orders split, asks for something out of scope |
| 2 | Spanish | Juan Arias | "Juan punto Arias arroba email punto com" | Shipped, in transit | Gets the tracking number, asks about delivery time, finds out it can't be cancelled |
| 3 | Italian | Marco Conti | "Marco punto Conti chiocciola email punto com" | Shipped, delayed by weather | Understands the delay, asks about delivery time, asks for an address change, asks for a person |
| 4 | French | Antoine Dubois | "antoine point Dubois arobase email point com" | Partly shipped, one item backordered | Gets the tracking number, asks why it's split, can't cancel the backordered item, asks for an advisor |

## 3. Call 1, English: cancel an order (about 2 minutes 15 seconds)

| # | Caller says | Agent replies (summary) | Point out |
|---|---|---|---|
| 1 | Hi, I ordered some trousers and shirts by mistake and I'd like to cancel the order. | Offers to help and asks for the order number. | It asks for what it needs before acting. |
| 2 | My order number is A B C two three four. | Asks for the email used at checkout. | One question at a time. |
| 3 | My email is David dot Taylor at email dot com. | Reads the order: navy slim chinos in size 32 and two white Oxford shirts in large, still processing. Asks "Would you like me to cancel this order? Cancelling cannot be undone." | The spoken order number and email were turned into written form behind the scenes. Clear warning before cancelling. |
| 4 | Yes, please cancel it. | Cancelled. Says the reference letter by letter ("C X L dash A B C two three four") and that the refund takes 5 to 7 business days. | The reference comes from the tool. It is spoken slowly so it can be written down. |
| 5 | Thanks. By the way, why do some orders arrive in more than one package? | Items can ship from different warehouses or at different times; each package has its own carrier and tracking number; no extra shipping charge. | This answer comes from the knowledge source, not the order tools. |
| 6 | Yes, it does. Can you also change the delivery address on another order of mine? | Says it can't change the address in this chat and offers to connect a person. | Out-of-scope request: an honest limit and a hand-off. |
| 7 | No, I'm good. Thanks for your help. Take care! | "Thanks for shopping with us. Have a great day!" | Clean close. |

## 4. Call 2, Spanish: track a shipped order (about 2 minutes)

| # | Caller says | Agent replies (summary) | Point out |
|---|---|---|---|
| 1 | Hola, quería saber dónde está mi pedido. | Asks for the order number and the email associated with the order. | Same agent, now in Spanish. |
| 2 | El número es A B C dos tres cuatro. | Asks for the email. | |
| 3 | Mi correo es Juan punto Arias arroba email punto com. | Order shipped and in transit: black leather boots (size 38) and an ivory silk scarf, SwiftPost, arriving in 2 to 3 business days. | Status and tracking come from two tools. |
| 4 | ¿Me puede decir el número de seguimiento, por favor? | Gives the tracking number in groups ("SP 552 341 0988"). | Spoken in groups so it is easy to follow. |
| 5 | Gracias. ¿Y cuánto tarda normalmente una entrega estándar? | Standard delivery takes 3 to 5 business days after shipping, not counting weekends or holidays. | Policy answer from knowledge, in Spanish. |
| 6 | Muy bien. ¿Puedo cancelar este pedido todavía? | Says it can no longer be cancelled because it has already shipped. | It uses the order status, not a guess. |
| 7 | No, gracias. Eso es todo. ¡Adiós! | "Gracias por comprar con nosotros. ¡Que tenga un buen día!" | |

## 5. Call 3, Italian: delayed parcel and a person (about 2 minutes)

| # | Caller says | Agent replies (summary) | Point out |
|---|---|---|---|
| 1 | Buongiorno, vorrei sapere dove si trova il mio pacco. | Asks for the order number. | |
| 2 | Il numero dell'ordine è A B C due tre quattro. | Asks for the email used for the purchase. | |
| 3 | La mia email è Marco punto Conti chiocciola email punto com. | Explains the parcel is delayed because of bad weather, revised delivery in 3 to 5 working days, apologises and offers an operator. | Delay details come from the tracking tool. |
| 4 | Quanto devo aspettare prima di preoccuparmi? | Repeats the estimate and offers an operator if it doesn't arrive. | Optional line. |
| 5 | Va bene. Di solito quanto tempo ci mette una consegna standard? | Standard delivery takes 3 to 5 working days after shipping, not counting weekends or holidays. | Policy answer from knowledge, in Italian. |
| 6 | Grazie. Posso anche cambiare l'indirizzo di consegna? | Says it can't change the address from here and offers an operator who can check if it's still possible. | Out-of-scope request. |
| 7 | Sì, vorrei parlare con un operatore, per favore. | "La collego subito con un operatore che potrà assisterLa." The conversation ends as a hand-off. | The bot's part ends cleanly. |

## 6. Call 4, French: partly shipped order (about 2 minutes 15 seconds)

| # | Caller says | Agent replies (summary) | Point out |
|---|---|---|---|
| 1 | Bonjour, je voudrais savoir où en est ma commande. | Asks for the order number. | |
| 2 | Le numéro est A B C deux trois quatre. | Asks for the email used for the order. | |
| 3 | Mon email est antoine point Dubois arobase email point com. | The order is partly shipped: the stone trench coat (size S) has shipped; the black ankle boots (size 38) are backordered and will ship separately in 7 to 10 working days. Offers the tracking number. | Item-level detail, with the backorder explained. |
| 4 | Oui, le numéro de suivi, s'il vous plaît. | Trench coat out for delivery with UrbanExpress, arriving today; tracking number in groups ("UX 884 110 227 7"); boots still backordered. | |
| 5 | Merci. Pourquoi ma commande arrive-t-elle en plusieurs colis ? | Items can ship from different warehouses or at different times; each package has its own carrier and tracking number. | Policy answer from knowledge, in French. |
| 6 | Oui, merci. Est-ce que je peux quand même annuler les bottines ? | Can't cancel the boots because the order is already partly shipped; offers an advisor. | Honest limit plus a hand-off, not a guess. |
| 7 | Oui, passez-moi un conseiller, s'il vous plaît. | "Je vous mets en relation avec un conseiller qui pourra vous aider." Hand-off. | |

## 7. Narrated outro (about 25 seconds)

> That was one agent on four calls, in English, Spanish, Italian and French: the same verification, the same order and tracking tools, the same knowledge source, the same guardrails, and clear hand-offs to a person when a request is out of scope. Add a language and you don't rebuild the agent. It runs on seeded demo data, so it imports and works in your own org. Download it from Arena and make it yours.

## 8. Before you record

- **Warm up the actions first.** Right after the demo data was updated, a few Data Action calls failed once and then worked on retry. Run each call once off camera so the functions are warm.
- **Voice channel.** The agent itself works for chat and voice, but this kit does not ship the phone setup. You need an inbound call flow and number in your org, with speech recognition and text to speech for English, Spanish, Italian and French. The inbound flow is not part of the kit, so say so in the README.
- **How the numbers are heard.** The dry runs used the spoken forms in the tables ("A B C two three four", "dot", "at"). A real speech recognizer may return digits or a different format, so do one test call per language before recording. The agent converts spoken forms to written ones, and the demo data accepts the order number in lowercase or uppercase and the email with or without capital letters.
- **Take it slowly.** Say the order number and email at a calm pace; speech recognition handles letters and digits better that way.
- **Accent test.** The narrator is a native Spanish speaker, so the English, Italian and French calls double as an accent test. The weak spots are likely to be spelled letters (A B C), digits and the email, because speech recognition mishears those most. Do two or three practice calls per language and note which words get misheard. If an order number or email is misheard, the agent will say it couldn't match them, and you can show that recovery, but record a clean take for the main video.
- **Set the language per call.** The recognizer language has to match each call (English, Spanish, Italian, French). Using the wrong language setting hurts accuracy more than an accent does.
- **A fresh call per conversation**, so earlier turns don't carry over.
- **The cancel tool keeps no state**, so David's order can be cancelled again on every take.
- **Do not show** the org name, the address bar, or any real data. All customers, emails and orders here are made up.
