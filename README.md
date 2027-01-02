# MailVault Local — Best One-Time Payment Alternative to cloudHQ Save Emails to PDF — 100% Local Gmail Archiver

Archive open Gmail threads as local tax, accounting, and legal PDF binders with SHA-256 integrity stamps. MailVault Local is a one-time payment alternative to cloudHQ Save Emails to PDF: it converts the Gmail conversation already open in your browser directly into a PDF on your computer, with no Gmail API, no Google OAuth, and no cloud upload. Accountants, freelancers, and anyone organizing correspondence can try short threads for free. Instead of a recurring cloud archiving SaaS, **pay $25 once for Pro**, compared with about $390 to $990 per year for cloudHQ email PDF tools.

Optimized for English and Latin-script tax and legal documents.

**[Install Free on Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/nhdphbehjgplhboocpjnihkmpccmiecj)** &nbsp;&nbsp;·&nbsp;&nbsp; **[Unlock Pro Lifetime on Payhip ($25 one-time)](https://payhip.com/b/GzSCF)**

One-time lifetime purchase. Works across Chrome, Edge, and Firefox. Pure offline activation. For personal use across your own browsers.

[Screenshots](#screenshots) · [Free vs. Pro](#free-vs-pro-one-time-lifetime) · [How It Works](#how-it-works-3-steps) · [Privacy](#100-local-privacy-architecture) · [FAQ](#faq)

## Screenshots

![MailVault Local previewing a Gmail thread of invoices and receipts before PDF export](assets/screenshot-1-thread-preview-1280x800.png)

*Preview the open Gmail thread before saving it.*

## Free vs. Pro (One-Time Lifetime)

| Feature | Free | Pro — $25 one-time lifetime |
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
| Billing | Free | One payment; no automatic renewal |

**[Unlock Pro Lifetime on Payhip ($25 one-time)](https://payhip.com/b/GzSCF)**

![MailVault Local Pro combining Gmail threads into an A4 PDF binder](assets/screenshot-2-pro-binder-1280x800.png)

*Pro combines queued threads into a single US Letter or A4 binder.*

![MailVault Local Pro confirming a saved Gmail archive ZIP and SHA-256 hashes](assets/screenshot-3-archive-zip-1280x800.png)

*Pro saves a batch archive ZIP and displays the integrity hashes.*

## What gets archived

- Thread subject, From, To, Cc, and the timestamp shown on the open conversation.
- Cleaned message text.
- Attachment names, plus the attachment files themselves when the open page session can read them. If a file cannot be read, its name and the message record are still kept.

Every compliance PDF is generated locally and includes a header and footer with the thread subject, From, To, and exact timestamp, the export date in UTC and local time, and a SHA-256 hash over the canonical subject, headers, body, and attachment names.

Pro can combine multiple queued threads into one binder. Its accounting summary CSV includes Date, From, To, Subject, Attachment Count, Attachment Filenames, SHA-256 Hash, and Message Excerpt. The batch ZIP contains the binder PDF, summary CSV, MANIFEST.txt, and locally readable attachments.

## Limitations

MailVault Local archives the open Gmail page. It is not a full mailbox backup service. The SHA-256 stamp helps a reviewer detect a later change to the archived text. It is a local integrity record, not a digital signature issued by a court or tax authority.

## How It Works (3 Steps)

1. **Install** [MailVault Local](https://microsoftedge.microsoft.com/addons/detail/nhdphbehjgplhboocpjnihkmpccmiecj) in Microsoft Edge. Open the Gmail conversation you want to archive, click the MailVault Local icon, and choose **Extract open Gmail thread**.
2. **Review** the extracted subject, participants, message text, and attachment names in the preview.
3. **Save** a free compliance PDF or copy the clean thread text. For a larger records file, use Pro to queue several threads and create a binder or archive ZIP.

## 100% Local Privacy Architecture

The open Gmail page is read in your browser, and the PDF is built on your computer. Message text and attachments are not uploaded to any server. The extension uses zero servers for processing.

- `activeTab`: grants access to the current Gmail tab when you click the extension.
- `scripting`: reads the content of the open Gmail conversation.
- `storage`: stores extension data and your Pro activation locally.

Zero cloud upload and zero telemetry: MailVault Local does not collect usage statistics or send your email records to PrintPackMaker. When you create a Pro archive, the extension retrieves readable attachments through the open Gmail session and packages them locally.

Read the [Privacy Policy](https://printpackmaker.com/privacy). This repository hosts the product overview; install the extension from the official Microsoft Edge Add-ons link above.

## FAQ

### Does it work on Chrome / Brave / Arc / Edge?

MailVault Local is offered for the desktop version of Microsoft Edge through [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/nhdphbehjgplhboocpjnihkmpccmiecj). Chrome, Brave, and Arc are also Chromium-based, but they are not the supported installation path for this Edge release. Archive your Gmail threads in Edge to follow the steps above.

### Is this a monthly subscription?

No. The free edition archives threads of up to three messages. [Pro costs $25 once](https://payhip.com/b/GzSCF) and permanently unlocks unlimited thread lengths, merged binders, and batch archives for this extension, with nothing to renew each tax season.

### Does it send my data to any server?

Your email content is processed on your computer and is not uploaded to PrintPackMaker. MailVault Local collects no telemetry. To include an attachment in a Pro ZIP, your browser may retrieve that file from Gmail using the session you already have open.

### How do I activate my Pro license key?

After buying Pro, find your key on the Payhip receipt or in the confirmation email. Open the archive workspace, click **Unlock Pro**, paste the key, and click **Activate Pro Key**. Activation is offline and does not require a MailVault account.

### How can I save a Gmail thread as a PDF without connecting my Google account?

Open the conversation and select **Extract open Gmail thread**. MailVault Local reads only the current tab after you click the extension, so there is no Google permission screen to approve.

### Can I combine multiple Gmail emails into one PDF for taxes or legal records?

Yes. Add conversations to the Pro binder queue and create a merged PDF on US Letter or A4 paper. The binder includes a table of contents and page numbers, and you can also export an accounting summary CSV.

### How do I download Gmail attachments along with the email PDF?

Choose the Pro batch archive ZIP. It contains the binder PDF, summary CSV, MANIFEST.txt, and attachments that the current session can read. Unreadable attachments are still recorded by name.

### Is MailVault Local a full Gmail backup tool?

No. It archives conversations that you open individually. It is intended for keeping selected records, such as invoices, receipts, and correspondence, rather than copying an entire mailbox.

### Does the SHA-256 stamp make the PDF a certified legal document?

The stamp lets a reviewer check whether the archived text has changed. It is a local integrity record and does not replace a digital signature or certification from a court or tax authority.

### What happens to my archived emails if I remove MailVault Local?

PDF, CSV, and ZIP files you already saved remain on your computer. Keep copies of those files and retain your Payhip email so you can reactivate Pro after reinstalling. For help with a missing key, reply to that receipt email.

## Support and non-affiliation

Support: [PrintPackMaker](https://printpackmaker.com), [contact support](https://printpackmaker.com/contact), or reply to your Payhip receipt email.

MailVault Local is an independent browser extension. Gmail and Google are trademarks of Google LLC. cloudHQ is a name of its respective owner. This product is not affiliated with, sponsored by, or endorsed by Google or cloudHQ.

## More Local-First Browser Tools by PrintPackMaker

If you keep all your records in your own files, these other PrintPackMaker extensions follow the same local-first approach.

| Tool | What it does | GitHub overview | Install free | Pro lifetime |
|---|---|---|---|---|
| **AI Chat Local Exporter** | Save ChatGPT, Claude, Gemini, and Grok chats as Markdown, PDF, JSON, or Word | [ai-chat-local-exporter](https://github.com/leeshixion/ai-chat-local-exporter) | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/ccbgkdlpfnidjgbcimknoopellmmbaim) | [Payhip — $12](https://payhip.com/b/0d3I2) |
| **MailVault Local** | Archive open Gmail threads as tax and legal PDF binders | [mailvault-local](https://github.com/leeshixion/mailvault-local) | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/nhdphbehjgplhboocpjnihkmpccmiecj) | [Payhip — $25](https://payhip.com/b/GzSCF) |
| **MapLeads Local** | Export Google Maps business leads and find prospects without websites | [mapleads-local](https://github.com/leeshixion/mapleads-local) | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/acmbhliipehhfbcnlponfjbmobbpkfcc) | [Payhip — $29](https://payhip.com/b/MBCyg) |
| **ShopExport Local** | Export Shopify products and variants, detect themes, and download images | [shopexport-local](https://github.com/leeshixion/shopexport-local) | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/lncliiapnfiikhnpdlnkgmainekoadak) | [Payhip — $24](https://payhip.com/b/etMWS) |
| **KDP Profit Lens** | Estimate Amazon KDP sales and calculate book royalties | [kdp-profit-lens](https://github.com/leeshixion/kdp-profit-lens) | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/ndpldgjccnkoggeckmofnaeccabfnenc) | [Payhip — $24](https://payhip.com/b/zjgl7) |
| **PrintPack Ratio Cropper** | Crop artwork into five print ratios with embedded DPI metadata | [printpack-ratio-cropper](https://github.com/leeshixion/printpack-ratio-cropper) | [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/cppgijicaajnkdihonccfbnbbdpbejda) | [Payhip — $15](https://payhip.com/b/bo4Fk) |
