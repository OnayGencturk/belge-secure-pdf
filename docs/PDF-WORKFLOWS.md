# PDF finishing and protected archives

Edit and review PDFs, choose how to protect the final copy, and archive eligible documents from a folder.

## Work where you clicked

Right-click the page where a comment, form field or unsigned signature field should go. The click anchors the new item; its settings appear in the collapsible right panel. Choose the type, name and dimensions, then apply the operation. Near a page edge, the new field is constrained to the page.

Enter your own name in **Comment author** before adding a comment or reply. The chosen name is remembered locally. Imported comment authors are preserved.

Use **Edit objects** to select and move an editable form field or unsigned signature field. Signed signature fields remain protected. Click **Edit objects** again to leave that tool. A signature field reserves space for signing; creating one does not sign or certify the PDF.

A new web link has a destination and visible text. If no separate label is supplied, the URL is used as its label. Adding the text and clickable link is one undoable operation.

## Sign and verify a PDF

Use a drawn, typed or uploaded mark for a visual signature. For certificate-based signing, select a compatible Windows certificate, card, token, or PFX/P12 file. Review the signature result in the signed copy. [See both workflows and the regional guidance](PDF-SIGNING.md).

## Choose PDF or Bsecure protection

The protected-save dialog offers **Standard PDF encryption (.pdf)** and **Belge Secure encryption (.bsecure)**. Standard PDF uses an opening password for compatible PDF readers. Bsecure places the PDF inside the same encrypted container format used by Office and Encryptor. The correct password is needed to decrypt it.

The standard PDF option requires at least eight characters; Bsecure requires at least twelve. Your administrator may require a longer password. Switching the selected format clears the password fields.

Bsecure export creates a separate protected copy. It does not change the continuous encrypted-work preference or replace the source document’s remembered password. Business destination and protection requirements continue to apply. Continuous encrypted work can prevent an explicitly requested standard-PDF output.

## Archive a folder deliberately

Open **Tools → Secure archiving** or the sidebar’s **Secure archiving** entry. Choose source and destination independently, then review the eligible files. Supported Word documents become PDFs; eligible PDFs can be preserved or protected. Only the selected source folder’s immediate eligible files are listed; subfolders are not scanned.

With **Encrypt archive** enabled, choose **Password-protected PDF archive** or **Bsecure archive (.bsecure)**. Each selected document creates its own encrypted output, using the archive password. Passwords are not written into reports.

![Standard PDF archive choice](images/pdf-archive-standard-light.png)

<details>
<summary>Standard PDF archive choice in the dark theme</summary>

![Standard PDF archive choice, dark theme](images/pdf-archive-standard-dark.png)

</details>

Originals remain by default. Removing verified source copies requires an explicit choice and separate confirmation, subject to Business policy. A resumed job rechecks already-verified outputs rather than treating interruption as permission to discard sources.

[Return to the PDF overview](../README.md)
