# DeedArc

Check an indicative UK bridging loan estimate for your company, find a figure in a deal document or see what needs attention on a saved case. DeedArc is a broker. Lenders make credit decisions and confirm terms. Estimates cover UK companies borrowing for their own business. Not financial advice.

## Try it in Claude

Add DeedArc once and open a new chat. Start with a guest quote. When you need a saved case, sign in on the same connection. If you already use the [DeedArc connector](https://claude.ai/directory/deedarc-mcp), reuse that connection. Try this question.

> My company needs £350,000 for six months to buy a commercial property in England valued at £700,000. We plan to refinance. What else do you need for a quote?

Check the facts Claude shows you before confirming. DeedArc returns an indication when it can price the deal. If pricing is unavailable, Claude explains what you can do next. You can also ask how to contact a person or compare a repayment with the proceeds you expect.

**Seeing “Unknown skill” in Incognito?** Stay in the same chat and ask in plain language. Try “Use DeedArc to review the guest quote above for eight months.” Check the new term before confirming. If a private request prompts you to reconnect, choose **Not now** to continue as a guest.

### Claude Code

If DeedArc is already available through your Claude account, use it there. Otherwise, in Claude Code 2.1.275 or later, run the following command and check that DeedArc appears once in `/mcp`.

```text
/plugin install deedarc --marketplace akii-technologies/deedarc-plugins
```

## Work with a saved case

Claude Code on Mac can show **Connected** and **Reconnect** together after you stop sharing a case. You can still ask for a guest quote in the same session. Use **Reconnect** only if you want to share a case again.

**Connect** can open DeedArc sign-in even when Claude says “No sign-in required”. If you are signed in, you may go straight to the permission screen. Choose your role, the case and only the files you need. Leave earlier messages out unless you want to share them. You can cancel without granting access.

- **Borrowers** can check progress, compare written proposals and prepare changes to permitted answers for review on DeedArc.
- **Authorised lenders** can check their assigned cases and shared files. Try “Does the solicitor’s letter confirm the seller received the deposit? Show me the page.”
- **Both roles** can ask a private question about selected evidence, reopen a permitted reply or prepare a support message. Review and send the message yourself on DeedArc.

## What the plugin shares

The four skills use one remote server at `https://mcp.deedarc.com/mcp`. They run no local scripts and need no access to your project files. Claude sends the details needed for the tool you request to DeedArc. Public estimates, repayment illustrations and contact details need no DeedArc account. Keep names, passwords and other private details out of public requests.

With your permission, Claude can receive case details, filenames, document excerpts, questions and replies. DeedArc saves private Deal Chat questions for up to 90 days. Check your authority to share the information and your Claude privacy settings first. Revoking access stops future private requests through that connection. It cannot erase copies already held by Claude.

Private access ends with your current DeedArc login, up to seven days from sign-in. Signing out of DeedArc or losing permission ends it sooner. To stop sharing, open [Connected apps](https://deedarc.com/agents/connections/) and disconnect the relevant grant.

Keep the plugin installed. After access ends, you can still ask for a guest quote, repayment illustration or contact details on the same connection. For private work, ask about your case again and approve a new selection.

[Claude setup](https://deedarc.com/claude/) · [Claude Code setup](https://deedarc.com/claude-code/) · [Tools and permissions](https://deedarc.com/docs/operations/) · [Contact DeedArc](https://deedarc.com/contact/) · [Privacy](https://deedarc.com/privacy/) · [Terms](https://deedarc.com/terms/)

## Find the right page

Start with [Get a quote](https://deedarc.com/quote/). For a saved case, choose your role below. Sign in if prompted. Opening a page does not grant access.

### Borrowers

- [Your cases](https://deedarc.com/borrower/)
- [Borrower updates](https://deedarc.com/borrower/updates/)
- [Document vault](https://deedarc.com/borrower/vault/)
- [Borrower sign-in methods](https://deedarc.com/borrower/sign-in-methods/)
- [Borrower API & app access](https://deedarc.com/borrower/integrations/)
- [Borrower webhooks](https://deedarc.com/borrower/updates/#webhooks)
- [Borrower help](https://deedarc.com/borrower/help/)

### Authorised lenders

- [Review queue](https://deedarc.com/lender/?view=queue)
- [Desk updates](https://deedarc.com/lender/?view=updates)
- [Team](https://deedarc.com/lender/?view=team)
- [Guides and rates](https://deedarc.com/lender/guides/)
- [Lender sign-in methods](https://deedarc.com/lender/sign-in-methods/)
- [Lender API & app access](https://deedarc.com/lender/integrations/)
- [Lender webhooks](https://deedarc.com/lender/?view=updates#webhooks)
- [Lender help](https://deedarc.com/lender/help/)
- [Panel application](https://deedarc.com/lender/onboarding/)

### Contact DeedArc

[Message the team](https://deedarc.com/contact/#property-enquiry). The team replies by email. Leave out passwords, verification codes, private links, financial records and documents.

For [privacy requests only](https://deedarc.com/privacy/#enquiries), use privacy@deedarc.com.

[Call +44 7575 539853](tel:+447575539853). Contact details checked on 2026-12-19. From 2027-03-19, check the [contact page](https://deedarc.com/contact/#property-enquiry) for the current number.
