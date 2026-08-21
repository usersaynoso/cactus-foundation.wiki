# UK Bookkeeping

Keep your books on your own site, and file your VAT return straight to HMRC from
the same place you keep the receipts.

---

## 1. What this does, and what it does not

**It does:** records what you spend and what you take, keeps the receipt with the
entry, works out your VAT return from those records, and files it with HMRC. It
reads a bank statement - CSV or PDF - and ties it back to what you have already
recorded, so you can see whether the two agree. It keeps journals for the things
that are not money moving, and a director's loan account for money you put in and
take out. It keeps a frozen copy of every return you file, and it locks the
entries behind a filed return so nobody can quietly change history.

**It does not:** run payroll, track stock, or send invoices to your customers. It
does not handle the Flat Rate Scheme, partial exemption, margin schemes or bad
debt relief. It is not Making Tax Digital for Income Tax. It handles one VAT
registration per site. It does not work out anybody's tax, including on a
director's loan - it shows you the position and points you at your accountant.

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

### Sales handed over by your shop

If this site also runs the Shop module and you have switched invoicing on there,
every invoice the shop raises arrives here on its own, as income, split by VAT
rate. Nobody types a sale in twice, and the rate split is the one the shop
actually charged rather than one worked out again afterwards.

**Settings → Bookkeeping → Sales from elsewhere on this site** is where you say
what happens to them:

- **Take sales handed over automatically.** On to start with. Switch it off if
  you also bring the same money in from a bank statement, because counting a
  sale twice makes a wrong return rather than an untidy one.
- **File them under.** Sales and turnover unless you say otherwise. Any income
  category you have made will do.
- **Record them as.** Records straight away, or drafts for somebody to look at
  before they count towards a return.

Each sale is recorded once and once only, against its invoice number, so the
shop can hand the same invoice over twice without it landing twice.

Two things worth knowing. A sale dated inside a VAT period you have already
filed cannot be posted - it would sit in a return nobody recomputes - so it is
saved as a draft instead and left for you to put right as a correction in the
open period. And a zero-rated sale is filed as zero-rated rather than exempt or
outside the scope of VAT: all three carry no VAT, but only the shop's own tax
table knows which it meant, and it only records the rate. If you sell something
genuinely outside the scope, record that one by hand.

### Importing a bank statement

First, tell it where your money sits. **Settings → Bookkeeping → Bank accounts**
is where you add your current account, your card, or petty cash. A statement is
imported *against* an account, so there has to be one before anything can come
in.

Then **Bookkeeping → Import**. Drop a statement anywhere on the card, or choose
it.

**A PDF works as well as a CSV.** Download the statement from your online
banking as either and it will be read: the table is found by looking at where
the columns sit on the page, the same way you would, so a bank we have never
seen still works. What will not work is a photograph or a scan of a paper
statement - there is no text in one of those to read, and it will say so rather
than guessing. Password-protected PDFs are refused too; save an unprotected copy
and import that.

Where the statement prints its own totals, they are checked against what was
read and shown back to you before anything is written: if the statement says
£261.95 went out and we only found £185.46, a line was missed and you will see
that on the screen rather than at the year end. The running balance down the
right-hand side is checked line by line for the same reason.

Then you review, one line at a time, and each one can go three ways:

- **Record it as a new entry.** It becomes a draft, with a category suggested
  from what you filed that name under last time. Drafts count towards nothing
  until you have been through them.
- **Tick it off against an entry I already have.** Most lines on most statements
  are things you have already recorded, and entering them again is the commonest
  way a set of books goes wrong. Where something in your books matches on amount,
  and on date and name closely enough to be sure, it is offered - with the reason
  it was offered, so you can disagree.
- **Leave it alone.** Anything already brought in from an earlier statement
  arrives set to this, so importing an overlapping range does not create January
  twice.

To review the drafts afterwards, follow the link the import gives you (or filter
the entries list to "Waiting for review"). Tick boxes appear when the list shows
only drafts, so a whole statement's worth can be recorded or removed in one go.

### Reconciling

**Bookkeeping → Reconcile** is the question "does what the bank says match what
the books say", and it is worth asking every month rather than every year.

The statement lines are kept exactly as the bank wrote them - that is the point,
because once the bank's version has been thrown away the question cannot be
answered. Each one is either ticked off against the entries that explain it, or
still open. A line is only ticked off when the entries matched to it account for
**all** of it, to the penny; a line that is half explained stays open and says
so, because "£2 of this is unexplained" has a habit of turning out to be a
£2,000 typo.

Lines that genuinely need no entry - a transfer between two accounts you own,
where the other side is already recorded - can be set aside with a note saying
why.

The top of the screen shows where you stand: what the bank last said the account
held, how many lines nobody has explained, and how much they come to. It also
tells you the other way round: entries in your books with no statement line
behind them at all, which usually means the statement they belong to has not
been imported yet.

### Journals

**Bookkeeping → Journals** is for the entries that are not money moving.
Depreciation. A cost that belongs in this year but will not be billed until
next. A bill paid in advance, part of which belongs to next year. Something
posted against the wrong thing. Money a director put in or took out other than
through the bank.

A journal has two sides and they have to add up - the database refuses a posted
one that does not, and says how many pounds apart the two sides are. There are
starting points for the handful most small companies actually need, which fill
in the wording and the two accounts and leave the amounts and the date to you.

**A journal never touches a VAT return.** Nothing posted here reaches any of the
nine boxes, under either scheme. Anything with VAT on it is a purchase or a sale
and belongs under Entries, where the VAT return can see it. That is not a gap to
be filled in later: "you never type a VAT box figure" is the promise the whole
thing rests on, and a journal that could reach box 1 would be exactly such a
figure.

Once posted, a journal is put right by reversing it rather than by editing it -
the same lines the other way round, on a date you choose. Both stay on the
record, which is what an accountant expects to see.

### The director's loan account

**Bookkeeping → Director's loan** keeps track of money you have put into the
company and money you have taken out that is not wages and not a dividend.

Two things move it, and both show on the one statement: transfers between you
and the company on a bank statement, coded to the director's loan category, and
journals posted to the loan account.

It is stated in words rather than in plus and minus signs, because which way
round it is matters rather a lot:

- **The company owes you.** The harmless direction. It can pay you back whenever
  it has the money, and there is no tax on doing so.
- **You owe the company.** The direction worth watching. If you still owe it at
  the company's year end and have not repaid it within nine months and a day, the
  company pays tax on it under section 455 and only gets that back once the loan
  is repaid. Owing more than £10,000 at any point in the year can also be a
  benefit in kind.

The screen shows where the account stood at your last year end and what the
dates mean, so it is a question you get asked in good time rather than one your
accountant raises when it is too late to do anything. It is a summary of your
position and not tax advice - check it with your accountant, whose job that is.

Set your year end under **Settings → Bookkeeping**, since that is what the
year-end position is worked out against.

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
entries, their lines, the evidence list, your journals and their lines, the
ledger accounts, the bank statement lines as the bank wrote them, what each one
was matched to, VAT periods, the frozen figures and workings of every filed
return, the log of every call made to HMRC, and the full history log. Worth
doing at year end, and the thing to do before you ever remove this module from
your site - removing it takes its tables with it.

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

**"There is no readable text in that PDF."** The statement is a scan or a
photograph of a paper one rather than a file downloaded from your online
banking. There is nothing in it to read, so it is refused rather than guessed at.
Download the statement itself from your bank, as a PDF or a CSV, and import that.

**"That PDF is password protected."** Some banks send statements locked. Open it,
save an unprotected copy, and import the copy.

**"We could not find a table of transactions in that PDF."** Usually the file is
a summary, a certificate of balance, or an annual statement of interest rather
than the statement itself. If it genuinely is a statement, import the CSV
version instead and say so - an unusual layout is worth knowing about.

**The statement totals do not agree with what was read.** The import says so
before writing anything. Check the lines on the screen against the PDF: it means
a line was missed or a column was read wrongly. Importing the CSV from the same
bank is the quick way past it.

**"This journal does not balance."** The two sides have to add up to the same
figure, and the message says how far apart they are. Save it as a draft if it is
half typed - a draft can sit unbalanced for as long as you like.

**A journal will not let you edit it.** Once posted it is put right by reversing
it, not by editing it, so both what was posted and what took it back stay on the
record. The Reverse button does the whole thing for you.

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
