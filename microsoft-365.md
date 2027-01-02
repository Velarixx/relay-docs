# Mail through Microsoft 365

[Documentation](README.md) › Mail through Microsoft 365

Programs can no longer read a Microsoft 365 mailbox with a password, and Microsoft is ending passwords for programs that
send mail too. Lockroom signs in as an application instead. After that nobody has to sign in for it again, and it keeps
working when somebody changes a password. Every edition of Lockroom includes it.

You can use it for:

- the mail Lockroom sends itself, such as invitations and new passwords
- the mailbox with answers to notification email
- [email inboxes](livechat-channels.md#email-inboxes) for your customers

You need somebody who can register applications and grant admin consent in Microsoft Entra, and an Exchange
administrator. All mailboxes must be in the same tenant.

## 1. Register Lockroom at Microsoft

Under **Administration → Email**, go to **Microsoft 365**. Lockroom shows these steps there as well.

1. In the Microsoft Entra admin centre, open **App registrations** and register an application called Lockroom, for a
   single tenant. It needs no redirect URI. Register a separate application even if you already have one for signing in
   to Lockroom, so that each has only the permissions it needs.
2. Under **API permissions**, choose **Add a permission → APIs my organization uses → Office 365 Exchange Online →
   Application permissions**. Add `SMTP.SendAsApp` to send and `IMAP.AccessAsApp` to read, or only the one you need. Then
   choose **Grant admin consent**.
3. Under **Certificates & secrets**, make a client secret and copy its **Value**. Note when it expires. Microsoft allows
   at most 24 months.
4. In Lockroom, fill in the tenant ID, the client ID, the secret and its date, and choose **Connect Microsoft 365**.

## 2. Give Lockroom access to a mailbox

The permissions alone do not give access to any mailbox. In the same place in Lockroom, type the email address of the
mailbox under **Give access to a mailbox**. Lockroom then shows the commands for Exchange Online PowerShell. An Exchange
administrator runs them once for each mailbox. It can take up to two hours before Microsoft lets Lockroom in.

The Object ID in the commands is the one under **Enterprise applications** in Microsoft Entra. The one under **App
registrations** is different and does not work.

## 3. Use the mailbox

- **For the mail of Lockroom:** under **Administration → Email**, set **Send email through** to **Microsoft 365** and fill in
  the mailbox. Save, and choose **Send test email**. Leave the sender empty to send as the mailbox itself.
- **For answers to notification email:** set **Read the mailbox with** to **Microsoft 365**, on the same page.
- **For your customers:** connect an [email inbox](livechat-channels.md#email-inboxes) and set **Read the mailbox with**
  to **Microsoft 365**. Only people who can change the workspace settings can choose a Microsoft 365 mailbox there.

To send from a different email address than the mailbox's own, give the mailbox **Send As** permission for it in
Exchange.

## When the client secret expires

Lockroom starts warning you 30 days before the date you filled in, under **Administration → Overview** and **Administration
→ Email**. Make a new secret at Microsoft, and fill in its value and date in Lockroom. You do not have to change anything
for the mailboxes.

Lockroom stores the client secret encrypted and never shows it again. Lockroom uses it to get tokens that are valid for a
short time, and keeps those only in memory.

## When it does not work

- **Microsoft does not let Lockroom into this mailbox.** Nobody ran the commands for it, they were run less than two hours
  ago, or they contain the Object ID from **App registrations**.
- **Lockroom lacks a permission at Microsoft.** It was not added, or nobody chose **Grant admin consent**.
- **Sending is turned off for this mailbox.** Run the commands again with **Lockroom also sends from this mailbox** on. It
  can take an hour or longer before Microsoft applies this. Leave **Security defaults** in Microsoft Entra on: Microsoft
  says they stop sending with a password, and Lockroom does not use one.
- **Microsoft does not accept the client secret.** Copy the **Value**, not the **Secret ID**.
- **Microsoft refused the sign-in.** The cause is often a Conditional Access policy for applications. Microsoft Entra
  shows the reason under **Sign-in logs → Service principal sign-ins**.

If your server has limited access to the internet, allow `login.microsoftonline.com` (port 443), `outlook.office365.com`
(port 993) and `smtp.office365.com` (port 587).
