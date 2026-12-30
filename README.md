# MailVault Local

**Archive open Gmail threads as local tax, accounting, and legal PDF binders with SHA-256 integrity stamps.**

100% local DOM-to-PDF: MailVault Local reads the Gmail conversation already open in your browser and builds the PDF on your computer. Zero Gmail API, zero Google OAuth, and no cloud upload.

**Pay $25 once for Pro**, compared with about $390 to $990 per year for cloudHQ email PDF tools.

**[Install free from Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/nhdphbehjgplhboocpjnihkmpccmiecj)** · **[Unlock Pro for $25, one time](https://payhip.com/b/GzSCF)**

Optimized for English and Latin-script tax and legal documents.

## Free vs Pro

| Feature | Free | Pro ($25 one-time lifetime license) |
|---|---|---|
| Preview the open Gmail thread | Yes | Yes |
| Thread PDF with compliance header | Up to 3 messages | Unlimited messages |
| Copy clean thread text | Yes | Yes |
| Merged tax or legal binder with table of contents and page numbers (US Letter or A4) | No | Yes |
| Multi-thread binder queue | No | Yes |
| SHA-256 integrity stamp | Yes, on the compliance PDF | Yes, plus integrity watermark and MANIFEST.txt |
| Accounting summary CSV | No | Yes |
| Batch archive ZIP with readable attachments | No | Yes |
| Custom filename templates, such as `YYYY-MM-DD_Sender_Subject` | No | Yes |
| Gmail API or Google OAuth | Not used | Not used |

[Get MailVault Local Pro — $25 lifetime license](https://payhip.com/b/GzSCF). No subscription.

## What gets archived

- Thread subject, From, To, Cc, and the timestamp shown on the open conversation.
- Cleaned message text.
- Attachment names, plus the attachment files themselves when the open page session can read them. If a file cannot be read, its name and the message record are still kept.

Every compliance PDF is generated locally and includes a header and footer with the thread subject, From, To, and exact timestamp, the export date in UTC and local time, and a SHA-256 hash over the canonical subject, headers, body, and attachment names.

Pro can combine multiple queued threads into one binder. Its accounting summary CSV includes Date, From, To, Subject, Attachment Count, Attachment Filenames, SHA-256 Hash, and Message Excerpt. The batch ZIP contains the binder PDF, summary CSV, MANIFEST.txt, and locally readable attachments.

## How to use

1. [Install MailVault Local](https://microsoftedge.microsoft.com/addons/detail/nhdphbehjgplhboocpjnihkmpccmiecj) in Microsoft Edge. Open the Gmail conversation you want to archive, click the MailVault Local icon, and choose **Extract open Gmail thread**.
2. Preview the thread or export a PDF for free. For Pro, click **Unlock Pro** in the archive workspace and paste the license key from your Payhip receipt or confirmation email.
3. Click **Activate Pro Key**. Pro activates offline and is saved locally. No MailVault account is required.

## Privacy and permissions

The open Gmail page is read in your browser, and the PDF is built on your computer. Message text and attachments are not uploaded to any server. The extension uses zero servers for processing.

- `activeTab`: grants access to the current Gmail tab when you click the extension.
- `scripting`: reads the content of the open Gmail conversation.
- `storage`: stores extension data and your Pro activation locally.

Read the [Privacy Policy](https://printpackmaker.com/privacy). This repository hosts the product overview; install the extension from the official Microsoft Edge Add-ons link above.

## Limitations

MailVault Local archives the open Gmail page. It is not a full mailbox backup service. The SHA-256 stamp helps a reviewer detect a later change to the archived text. It is a local integrity record, not a digital signature issued by a court or tax authority.

## Support and non-affiliation

Support: [PrintPackMaker](https://printpackmaker.com), [contact support](https://printpackmaker.com/contact), or reply to your Payhip receipt email.

MailVault Local is an independent browser extension. Gmail and Google are trademarks of Google LLC. cloudHQ is a name of its respective owner. This product is not affiliated with, sponsored by, or endorsed by Google or cloudHQ.
