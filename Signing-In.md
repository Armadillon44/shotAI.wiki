# Signing In

Your organization can set shotAI up so the AI features work with your **work account**, the
same Microsoft account you use for email. You don't need an API key: nothing to buy, request,
or paste. You click a button, sign in in your browser, and **✨ Generate SOP with Claude**
works. Access is granted by your IT department.

## Which mode is your copy in?

Open **Settings → AI**. If **AI SOP generation** is off, turn it on: the sign-in controls only
appear while it's on.

- **Sign-in is set up** if you see a **Microsoft sign-in** group with a **Sign in with
  Microsoft** button. Signed out, it reads *"Sign in with your work account to use AI
  features. No API key needed, access is granted by your organization."* Once you're signed
  in, it reads *"shotAI uses your work account for AI features. No API key needed. Configured
  by your organization."* followed by **Signed in as** your account.
- **Sign-in is not set up** if the only credential control on the tab is an **Anthropic API
  key** group with a `sk-ant-…` field, and **Microsoft sign-in** isn't mentioned anywhere. Use
  [[Generating SOPs with Claude]] instead.

Either way, the tab also shows **Model**, **Tone**, **Effort** and **Custom instructions
(optional)**. Only the credential part differs between the two modes.

Where sign-in is set up, a collapsed **Use my own Anthropic API key instead** button is still
there, so you can save a key of your own. It only takes effect once you **Sign out**: while
you're signed in, shotAI uses your work account and leaves a saved key alone.

## Sign in

1. Open **Settings → AI** and make sure **AI SOP generation** is on.
2. Click **Sign in with Microsoft**. The button changes to **Waiting for your browser…**.
3. Your default browser opens a Microsoft sign-in tab. Sign in the way you normally sign in to
   work services.
4. When it worked, the tab says: *"Signed in to shotAI. You can close this tab and return to
   the app."* Close the tab. (If it says *"shotAI sign-in failed"*, close the tab and click
   **Sign in with Microsoft** again.)
5. Back in shotAI, the group shows **Signed in as** your account, and the button now reads
   **Sign in again**.

In an open project, the **✨ Generate SOP with Claude** button is greyed out until shotAI has a
credential, with a **Sign in with Microsoft in ⚙ Settings** link beside it. If you already have
your own API key saved, the button stays enabled and uses that key until you sign in.

## Staying signed in

You stay signed in between launches, so this is normally a one-time thing. You do **not**
re-authenticate for every generation: shotAI renews your access quietly during a generation you
asked for.

The sign-in is saved encrypted on your machine. If it can't be read (for example if your
Windows profile was moved or restored onto a different machine), shotAI just asks you to sign in
again. It isn't an error and nothing is lost.

## Sign out, and signing in again

- **Sign out** removes the saved sign-in from this machine. AI features stop working until you
  sign in again, unless you have your own API key saved, in which case shotAI falls back to it.
- **Sign in again** (the same button, renamed once you're signed in) gets you a fresh sign-in.
  Use it after your IT department grants you access, or if AI features start refusing you.
- To sign in as a **different account**, click **Sign out** first, then sign in again. Signing
  out clears the account shotAI has saved, but not the Microsoft session in your browser: if
  your browser signs you straight back in as the same account, sign out of it there too, or ask
  your IT department.

## Test connection

**Test connection** appears once you're signed in. It runs three checks in order and tells you
which one failed, then shows a **Connected** or **Error** chip. Hover the chip to see the
message. There are three legs because the failures look identical otherwise:

- **Microsoft sign-in** means shotAI couldn't get a current token for your account from
  Microsoft. Usually the saved sign-in has aged out or couldn't be read, and Microsoft wants
  you to sign in yourself again. Fix: sign in again.
- **Claude access** means the Microsoft half worked but Anthropic wouldn't give your account
  Claude access. This is nearly always the permission your IT department grants: see the next
  section. It can also mean shotAI couldn't reach Anthropic at all, if you're offline or a
  network problem is in the way.
- **Claude API** means both halves of sign-in worked and the problem is the request itself: the
  **Model** you picked isn't available to your sign-in, that sign-in isn't permitted to use it,
  or you're being rate limited. A network problem can show up here or under **Claude access**.

## If Claude access hasn't been granted yet

**This is the common one.** You signed in successfully, **Signed in as** shows your account,
and it still doesn't work: **Test connection** reports an error starting with **Claude
access:**, or a generation fails saying your Claude access was refused.

Signing in proves who you are. Being allowed to use Claude through shotAI is a **separate
permission your IT department grants** to your account. Nothing you can change on your own
machine will fix it.

What to do:

1. The error is followed by a **request access** link. It's there on any machine set up for
   sign-in. Where your IT department supplied a link, it opens your organization's own request
   page in your browser. Where they didn't, it opens shotAI's public issue page on GitHub, which
   is not the place for an internal access request: if you land on a GitHub page, close it and
   email **IT.Helpdesk@lacrossefootwear.com** instead.
2. Wait until IT confirms your access is granted.
3. **Then click Sign in again**, and run **Test connection**.

> **Signing in again is required, and a retry is not enough.** After IT grants your access,
> clicking **Test connection** over and over will keep failing. shotAI is still holding the
> sign-in it got from Microsoft *before* the permission existed, and that one carries no trace
> of it. For as long as that held sign-in is valid, up to about an hour and a half, a retry
> keeps failing. Signing in again picks the new grant up straight away, which is why it's the
> fix rather than waiting it out. The app says so too: *"Your sign-in worked. If Claude access
> has not been granted to your account yet, request access, then use Sign in with Microsoft
> again, a retry only picks up a new grant after a fresh sign-in."* (While you're signed in,
> that button is labelled **Sign in again**.)

If it still fails after a fresh sign-in, send IT the exact wording of the error. Some messages
include a request id, which is what they need to look up the reason.

## Privacy

- **Your password goes to Microsoft, in your browser.** shotAI never sees it, never stores it,
  and has no password field.
- shotAI contacts Microsoft **when you click Sign in with Microsoft**, **when you click Test
  connection**, and to renew your access during a generation you asked for. Each of those
  follows something you did: it never signs you in on its own. The once-a-day check for a newer
  version of shotAI is still the only thing shotAI does on its own initiative (see
  [[Installation]]).
- What's kept on your machine: the account name shown as **Signed in as**, plus the sign-in
  itself, stored encrypted. The short-lived access tokens are never shown to you.
- **Signing in does send one new thing to Anthropic.** shotAI trades your Microsoft sign-in for
  short-lived Claude access at Anthropic's token endpoint, so that sign-in token goes to
  Anthropic too. **Test connection** does the same trade, which is how it checks your access.
  Your screenshots and captions still go out only in a generation you approve on the review
  screen. See [[Generating SOPs with Claude]].

## No sign-in where you work?

If your organization hasn't set this up, nothing here applies to you and there's no setting to
turn it on locally. shotAI works with your own Anthropic API key instead, and capture, editing,
redaction, and export need no key at all. See [[Generating SOPs with Claude]]. If you think
your organization should set up sign-in, ask your IT department.

---

**Next:** [[Generating SOPs with Claude]].
