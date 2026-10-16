[pretix](https://pretix.eu) is the ticket shop of Cosmos, at **https://pretix.cosmostue.nl**. It runs on the production server as a separate application next to the website (see [Servers](https://github.com/CosmosTUe/Cosmos/wiki/Servers)).

Payments go through **Mollie** (iDEAL and others). Ticket emails are sent from noreply@cosmostue.nl. Tickets are PDFs with a QR code; the Apple Wallet download is switched off because there is no Apple pass certificate. This is annoying, but what's more annoying is paying 99 FUCKING EUROS for an Apple Developer License.

## Selling tickets for an event

1. In pretix, copy an existing event (or the `TEMPLATE` event) and set the name, dates, products and quotas. Put the shop live.
2. On the website, edit the event and paste the shop's link (for example `https://pretix.cosmostue.nl/cosmos/my-event/`) into **Ticket shop link**.
3. The event page then shows the pretix ticket widget automatically. No embed code is needed in the description.

The website does not talk to pretix's API. The only connection is that widget.

## Accounts

pretix has its own user accounts, separate from the website. Ask the web committee or the board for access to the organizer you need.
