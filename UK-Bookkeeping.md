# UK Bookkeeping

Keep your books on your own site, and file your VAT return straight to HMRC from
the same place you keep the receipts.

---

## 1. What this does, and what it does not

**It does:** records what you spend and what you take, keeps the receipt with the
entry, works out your VAT return from those records, and files it with HMRC. It
keeps a frozen copy of every return you file, and it locks the entries behind a
filed return so nobody can quietly change history.

**It does not:** run payroll, track stock, or send invoices to your customers. It
does not handle the Flat Rate Scheme, partial exemption, margin schemes or bad
debt relief. It is not Making Tax Digital for Income Tax. It handles one VAT
registration per site.

The important bit: **you never type a VAT box figure.** Every one of the nine
boxes is worked out from your entries, and there is no box on any screen you can
type into. That is what HMRC means by digital links, and it is the whole reason
this exists in the shape it does.

---

## 2. Before you start

You will want:

- Your VAT number.
- To know whether you are on the standard scheme (VAT counts when you invoice) or
  cash accounting (VAT counts when the money moves).
- To know how often you file - usually every three months.
- A Government Gateway login for the business, if you want to file from here.

---

## 3. Getting started without HMRC

You do not need HMRC to start, and it is worth not bothering with them until you
have seen this working.

Go to **Settings → Bookkeeping** and fill in your business name, VAT number,
scheme and how often you file, plus the dates your first VAT period starts *and
ends* - both are on your HMRC registration letter and in your VAT account.

The end date matters more than it looks. HMRC ends every return period on the
last day of a calendar month (quarterly filers sit in one of three "stagger
groups": periods ending Mar/Jun/Sep/Dec, Apr/Jul/Oct/Jan or May/Aug/Nov/Feb),
so the first period runs from the day your registration took effect to the end
of your first stagger month, and is rarely a neat three months. Registering on
10 July with periods ending in October gives a first period of 10 July to
31 October; every period after that follows calendar months. If you leave the
end date empty we assume the nearest month end, which is right for most people
but can be a month out either way - HMRC's letter settles it.

Each period is laid out with its due date: one calendar month and 7 days after
the period ends (the 31 October period is due 7 December), which is also the
day the payment must have cleared. Annual accounting differs - two months after
the period ends - and any period matched to a real HMRC obligation shows HMRC's
own due date instead.

Changed the dates after periods were already laid out? Press **Lay out periods
from my settings** on the VAT returns screen: untouched periods (open, nothing
finalised or filed against them) are re-laid to match; anything with history is
left exactly where it is.

Then open **Bookkeeping** in the sidebar and start recording.

The first tab is an **Overview**: where the VAT stands so far this period, when
the next return is due and how many days you have, this month's money in and
out, anything still waiting for review, and your latest entries. Every figure on
it links to the screen where you can act on it.

From here everything works except the actual filing: entries, receipts, the nine
boxes, reports, exports, and marking a return as filed once you have sent it some
other way. Most people run it like this for a few weeks first, and some people
run it like this forever.

### Recording entries

The entry form suggests names you have dealt with before as you type, and when
you pick one it pre-fills the category their entries usually go under - a
suggestion only, and it never overrides a category you have already chosen.
Pressing Enter saves.

### Importing a bank statement

**Bookkeeping → Import** reads a CSV from your bank - the common banks are
recognised by their column headings, and anything else can be mapped by hand.
Drop the file anywhere on the card, or choose it. Everything lands as a draft:
nothing counts towards a VAT return until you have reviewed it and said so.

To review a batch, follow the link the import gives you (or filter the entries
list to "Waiting for review"). Tick boxes appear when the list shows only
drafts, so you can record or remove a whole statement's worth in one go - rows
that look like copies of something already recorded arrive unticked.

---

## 4. Why you need your own HMRC credentials

Short and honest: Cactus is open source and you host it yourself, so we cannot
ship a shared key. HMRC issues credentials to the business that runs the
software, and that is you rather than us.

It is about ten minutes of forms, then a wait. Do it well before a return is due.

---

## 5. Creating a Developer Hub account

Register at HMRC's developer portal. You will get a confirmation email; click the
link in it, set a password, and you land on an applications list which is empty.

---

## 6. Creating a sandbox application

Create an application and name it after your site. Subscribe it to **VAT (MTD)**,
version 1.0, and to **Test Fraud Prevention Headers** - the first is the API this
module files through, the second is what lets the settings tab ask HMRC to check
the details we send before you apply for production access.

You will be given a **Client ID** and a **Client Secret**. The secret is shown
once. Copy it somewhere safe before you leave the page; if you lose it you can
issue a new one, but you cannot see the old one again.

---

## 7. The redirect URI

HMRC needs to know exactly where to send people back to after they sign in.
Register this, exactly:

```
https://<your-domain>/api/m/uk-bookkeeping/hmrc/callback
```

The settings tab prints the correct one for your site with a copy button next to
it. Use that rather than typing it: a trailing slash, or `www.` where you have
none, is enough for HMRC to refuse the connection with a message that will not
tell you why.

It does not contain your admin address, on purpose. Rename that whenever you like
and this keeps working.

---

## 8. Putting the credentials on your site

Paste the client ID and client secret into **Settings → Bookkeeping**, in the
HMRC card - the same numbered steps are printed there, with links to the
Developer Hub pages they happen on. Saving stores them with the site's other
credentials (they are environment variables, `HMRC_CLIENT_ID` and
`HMRC_CLIENT_SECRET`, managed exactly like the rest); they take hold on the
next deployment, which the site will prompt you for. Storing them needs a site
administrator - the form saves through the same door as every other credential.

Running locally, environment variables come from `.env.local` instead: set the
two names above and restart the dev server.

Never paste them into a page, an email or a support ticket. They are not stored in
your site's database and they are never shown back to you anywhere in the admin.
If a secret leaks, revoke it on the Developer Hub and issue a new one.

---

## 9. Testing against the practice service

HMRC runs a practice service - a complete copy of the real thing that files
nothing. Create a **test user** on the Developer Hub and it hands you a fake
Government Gateway login and a fake VAT number.

Leave the environment set to the practice service in Settings, connect, fetch
your obligations, and file a test return. An amber banner sits across every
bookkeeping page while you are in practice mode, and it will not go away until you
switch. That is deliberate: the one genuinely dangerous thing this software could
let you do is believe you have filed when you have filed against a test service.

---

## 10. Applying for production access

Once you are happy, apply for production credentials on the Developer Hub. They
will ask what your software does, want a demonstration, and want evidence that you
send fraud prevention headers correctly - which this module does on every single
call, and keeps a record of.

**HMRC take up to ten working days**, and they do come back with questions. Do not
leave this to the week your return is due.

Before you apply, use **Have HMRC check the details we send** in Settings →
Bookkeeping. HMRC run a checker for exactly this, and it answers in seconds
rather than in ten working days. It only works against the practice service,
which is where you should be at this point anyway. A clean result is worth
screenshotting for the application.

### Checking it end to end

Once your sandbox credentials are in and you have a test user, work through this
in order. Each step proves the one after it is worth attempting.

1. **Connect.** Settings → Bookkeeping → Connect to HMRC. Sign in as your test
   user. You should land back on the settings page with the connection showing
   as live and the test user's VAT number beside it.
2. **Check the details we send.** The button described above. Aim for no errors;
   warnings about values a website cannot see are expected and fine.
3. **Fetch your obligations.** Bookkeeping → VAT returns → Refresh from HMRC.
   Periods should appear with real due dates. If nothing arrives, the VAT number
   is the first thing to check.
4. **Record something** in the earliest open period, with a receipt attached.
5. **Finalise it** and look at the nine boxes. Expand a couple and check the
   entries listed are the ones you expect.
6. **File it.** You should get a reference number back and an email receipt.
7. **Try to edit the entry you just filed.** It should refuse, and offer you a
   correction instead. If it lets you, stop and report it - that is the one
   thing this software must never do.
8. **Post that correction** and confirm it lands on the *next* period rather
   than the one you just filed.

Steps 1, 3, 6 and 7 are the ones worth repeating after any update.

---

## 11. Going live

Add the production Client ID and Secret to your hosting environment variables and
redeploy. Switch the environment setting to the real service, then **reconnect** -
production credentials mean a fresh sign-in, the practice connection does not
carry over.

Check the amber banner has gone, and that the VAT number and the obligations you
can see are your real ones.

---

## 12. Filing a return

Open **Bookkeeping → VAT returns** and pick a period. You will see all nine boxes,
and you can expand any of them to see exactly which entries made that number and
click through to each one.

1. **Finalise.** This freezes the figures and takes a copy of the workings. You
   can still reopen it.
2. **Send it to HMRC.** You will be shown HMRC's declaration - that the
   information is true and complete - and asked to agree before anything moves.
   Then the figures are worked out again and compared with what you froze. Any
   difference at all stops the submission and tells you which figures moved - so
   what goes to HMRC is provably what you approved.
3. **Keep the receipt.** HMRC give you a reference number, which is stored on the
   period, and we email you a copy.

The VAT returns page can also show **Money with HMRC**: what HMRC says is owed
and the payments it has received over the last year. Their figures, shown beside
yours for comparison - never merged with them.

That email is worth keeping. As well as the figures, it carries a **records
fingerprint** - a short code worked out from every entry behind the return. It
only stays the same for as long as those entries do. Sitting in your inbox, where
this software cannot reach it, it is what would catch anyone quietly rewriting
your history later.

**Filed it somewhere else?** Use "I filed this somewhere else" instead. It records
the fact and locks the entries exactly as if it had gone from here, which keeps
your books honest even if production access never arrives.

---

## 13. Fixing a mistake

Once a return is filed, everything on it locks and stays locked. There is no undo,
by design, and it is enforced deep enough that no amount of clicking will get
round it.

Corrections are new entries in your current period. Open the locked entry, press
**Post a correction**, and record what should have happened; it lands on the
current return and is linked back to the original.

HMRC let you put a mistake right on your next return when the net value of your
errors is £10,000 or less, or is between £10,000 and £50,000 and no more than 1%
of your box 6 sales figure. Above that they want telling separately, through their
online error correction service. The VAT returns page keeps a running total of
your corrections and tells you which side of the line you are on. Those thresholds
are settings rather than fixed numbers, so if HMRC change them it is a quick edit
rather than waiting for an update.

---

## 14. Keeping your records

HMRC expect six years. Two things follow.

**Your receipts are never tidied away.** The media clean-up that offers to remove
unused files knows these are in use and leaves them alone. It also does not matter
if somebody deletes one from the media library by hand - the download still works.

**Take copies.** Under **Reports** there are spreadsheet exports of everything:
entries, their lines, the evidence list, VAT periods, the frozen figures and
workings of every filed return, the log of every call made to HMRC, and the full
history log. Worth doing at year end, and the thing to do before you ever remove
this module from your site - removing it takes its tables with it.

Reports also show a **month-by-month** view of the range - money in, money out,
profit and the VAT position for each month - alongside the profit and loss.

---

## 15. When something goes wrong

**"Your HMRC connection has expired."** Connections last around eighteen months
and then need renewing. Go to Settings → Bookkeeping and press Reconnect.
Everything except filing carries on working meanwhile. You will also see this
straight after restoring a backup onto a different site, which is expected -
reconnect and carry on.

**No obligations come back.** Either HMRC genuinely has nothing outstanding for
that VAT number, or the VAT number is wrong, or the Government Gateway account you
connected is not the one authorised for it. Check the number first.

**HMRC refused the return.** Their own message is shown, along with a reference
number they will ask for if you ring them. The period stays finalised and nothing
has been filed, so nothing is lost - fix what they are complaining about and try
again.

**"HMRC says this period has already been filed."** Usually an earlier attempt
reached them and the answer never got back to us. Press **Check with HMRC**: it
asks what they are holding, and if it matches your figures exactly it tidies the
record up here without sending anything again. If it does not match, it says so
and changes nothing - that one needs a phone call rather than another button.

**"Your records are not being protected."** A red banner meaning the safeguards
that stop a filed return being edited are missing or switched off in your
database. Redeploying your site puts them back. Until then, treat anything filed
as unprotected, and if you did not switch them off yourself, find out who did.

**A receipt will not upload.** PDFs, JPEGs, PNGs and WebP up to 15 MB. iPhone
photos in HEIC format are refused with instructions - share the photo as a JPEG,
or set Camera to Most Compatible. Files are checked against their actual contents
rather than their name, so something renamed to `.pdf` is turned away.

**"That date falls in a VAT period already filed."** Exactly what it says. Record
it in the current period as a correction instead; the button to do that is right
there. On cash accounting the same applies to the date the money moved, not just
the invoice date - a payment cannot land inside a return that has already gone.

**"The scheme cannot simply be flipped."** Changing between standard and cash
accounting is refused while an open VAT period already holds entries, because the
changeover affects which return those entries land on. File the open period
first, then change the scheme; periods that are still empty follow the new
setting on their own.

**The connection drops mid-filing.** If the line goes down while HMRC is being
called, the page says so plainly and offers **Check with HMRC** - which asks what
they are holding without sending anything again. Use that rather than pressing
submit twice.
