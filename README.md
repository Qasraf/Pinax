<img src="media/quill.png" width="64" alt="Pinax quill">

# Pinax

Pinax is a desktop app for writing and formatting books. Open a manuscript from your local library, work chapter by chapter, then export a print PDF, a reflowable EPUB, or an editable Word document. Manuscripts autosave on your computer. Once you activate Pinax, you can write, preview, and export offline.

[Website](https://pinax.qasra.org/) · [Downloads](#download-and-install) · [Activation](#activation) · [What you can do](#what-you-can-do) · [AI and MCP](#ai-and-mcp)

## Download and install

| Platform | Release | Installer |
| --- | --- | --- |
| macOS 14 or later, Apple silicon and Intel | [Mac 1.0.4](https://github.com/Qasraf/Pinax/releases/tag/mac-v1.0.4) | <a href="https://github.com/Qasraf/Pinax/releases/download/mac-v1.0.4/Pinax-1.0.4.dmg"><img src="media/platform/apple-mark.svg" width="20" height="20" alt=""> Download DMG</a> |
| Windows 10 or later, x64 (Intel and AMD) | [Windows 0.2.2](https://github.com/Qasraf/Pinax/releases/tag/windows-v0.2.2) | <a href="https://github.com/Qasraf/Pinax/releases/download/windows-v0.2.2/Pinax_0.2.2.exe"><img src="media/platform/windows-mark.svg" width="20" height="20" alt=""> Download EXE</a> |

On Mac, open the DMG, drag Pinax into **Applications**, then open Pinax from that folder. On Windows, run the EXE and open **Pinax** from the Start menu. The Windows installer is unsigned and Windows may show a SmartScreen notice.

> [!IMPORTANT]
> The Windows installer is unsigned for now. Windows may ask you to confirm that you want to run it or show the publisher as **Unknown**.
>
> After I published the Mac version, enough Windows users asked for a version of their own that I brought in an external Windows developer to build that edition. Before publishing it, I tested it with around 100–150 Windows users connected to the wider academy community. After release, I learned that some users see a SmartScreen warning when they open the installer.
>
> I’ll sign the Windows installer when I have time to return to it.
>
> If you’d like to check the installer before opening it, download it from the [official Pinax website](https://pinax.qasra.org/download) or [GitHub Releases](https://github.com/Qasraf/Pinax/releases/tag/windows-v0.2.2). You can scan the file with Microsoft Defender or your antivirus and compare its SHA-256 checksum with the one attached to the GitHub release. If your antivirus flags the file, leave it unopened and let me know what it reported.

Each release includes a SHA-256 checksum. Both installers are also on the [Pinax download page](https://pinax.qasra.org/download).

## Activation

Free signup is available during the current signup window. One verified email can activate **two devices total**. Use both slots for Macs, both for Windows PCs, or one of each.

1. On [Sign Up](https://pinax.qasra.org/signup), enter the email you plan to use and select **Continue**.
2. Pinax emails a one-time **login code**. Enter it and select **Verify Code** to open My Licenses. If it expires, use **Resend Code**.
3. Open Pinax on the computer you want to activate and copy the **device code** shown in the app.
4. In [My Licenses](https://pinax.qasra.org/licenses), select **Get Key** for an available slot. Choose **Mac** or **Windows**, paste the device code, and generate the key.
5. Choose **Copy Activation Code**, return to Pinax on that computer, and paste it into the activation screen.

The email code signs you in to the website. The device code identifies the computer, and the signed activation code unlocks Pinax on that computer. For a reinstall on the same device, sign in to **My Licenses** and copy the existing activation code from its slot. Use a new slot when activating a second computer.

## What you can do

### Start, resume, and organize a book

Start with **New Book**. Add your title and author, then add and name chapters as the manuscript grows. Open the library to switch to another saved book. Pinax saves changes locally. On Mac, **File → Show Local Library in Finder** opens the library folder, and **File → Save Library** lets you save explicitly.

On Mac, **New Book** also lets you set the language and print size. Drag chapter rows in the sidebar or use **Move Up** and **Move Down**. The printed contents follows the chapter order. Chapter and manuscript word counts are visible while you write.

### Bring a Word manuscript into the Mac edition

Use **File → Import Word** and select a `.docx` file. Word Heading 1 starts a new chapter. A manuscript without Heading 1 opens as one chapter. Heading 2 and Heading 3, direct bold, italic and underline, explicit page breaks, footnotes, and supported embedded images carry over. Table text imports as plain content. Check complex tables, list numbering, endnotes, and drawings in the original file if your manuscript relies on them.

### Write and format chapters

Use **Write** to edit the text and **Preview** to inspect the output. Both editions support right-to-left writing, for example for Urdu. Select a writing direction that suits the book. Zoom in to work on a passage, or zoom out to see more of the page.

The Mac toolbar formats selected text in bold, italic or underline and can change its size. **Use Book Default** clears a text-size override. Use the **Paragraph** menu for subheadings, block quotes, first-line indents, alignment and explicit page breaks. Book-wide controls set the font, type size, line spacing and default alignment. The sun or moon button switches the writing workspace.

Set a **chapter drop cap** when you want the first letter of an opening paragraph to span several lines. Set it separately for each chapter.

### Place images and add footnotes

In **Write**, place the cursor where the figure belongs. On Mac, use **Insert Photo**, then move or resize the image with the page guides and handles. Double-click it to edit its caption and alt text. On Windows, use **Add Image**, choose a PNG or JPEG, then set a caption and width. Preview the chapter to check the placement.

Use the footnote control at the point you want to cite and enter the note. On Mac, reopen the marker to edit or remove it. In the Mac print layout, a note follows its reference to the page where it lands, and a long note can continue on the next page. In Windows, check the chapter's numbered references and notes in **Preview** before exporting.

### Lay out a print book on Mac

Use the sidebar to edit the **Title Page**, **Copyright**, **Preface** and **Contents / Index**. The **Include in book** control decides which pages appear. Pinax calculates chapter start pages for the printed contents. Front matter can use Roman numbers while Chapter 1 starts at page 1.

Set a trim such as 5 × 8 or 6 × 9 inches, or choose A4, A5 or US Letter. Adjust inside, outside, top and bottom margins independently. **Automatic gutter** adds room at the binding side for longer books. Set left and right running headers and the footer position in **Headers & Footers**. You can start Chapter 1 on a right-hand page and choose whether chapter openings show running headers.

## Preview and export

On Mac, open **Preview → Print** to check trim, chapter openings, page numbers, running headers and footnotes. Navigate with the page arrows or jump to a page number. Use **Preview → Ebook** to look through the book as continuous, reflowable text. Windows 0.2.2 has its own **Write** and **Preview** views and a smaller set of layout controls.

| Format | When to use it | What to check |
| --- | --- | --- |
| PDF | You need fixed pages for a print proof or sharing. | Review page breaks, image placement, and notes in the exported file. |
| EPUB | You want a reflowable book for ebook readers. | Images and captions travel with the file. Numbered references link to their notes, with links back to the text. Font size and page breaks can vary by reader. |
| Word | You want an editable manuscript for an editor or collaborator. | Pinax embeds images and exports native Word footnotes. Word paginates the file itself. Update any contents fields in Word if page references are stale. |

## AI and MCP

Open **Integrate with AI** from the library. Use **Copy Prompt** if you want to work in a chat. Use **MCP** if you want to give a compatible desktop AI client access to one selected book under permissions you control.

### Copy Prompt

1. Click **Copy Prompt** and paste the writing instructions into your AI chat.
2. Add the chapter topic, language, audience, and tone. Share excerpts only if you want that provider to receive them.
3. Review the result and paste the passages you want into Pinax.

The button copies writing instructions to your clipboard. You decide what text to send when you paste into the chat.

### Connect a local MCP client

MCP stands for **Model Context Protocol**. A compatible client uses the configuration generated by Pinax to start a local process over standard input and output. The connection is scoped to the book you select.

1. Open **Integrate with AI** and select a saved book.
2. Choose the permissions for that session. **Read** lets the client retrieve existing chapter text. **Draft** lets it propose a new chapter for your review. You can grant either permission on its own or both together.
3. On **Mac**, click **Enable MCP**, then **Copy MCP Configuration**. Keep the integration screen open while working. On **Windows**, click **Enable and Copy Config**.
4. Add the copied `pinax` entry to the local MCP server settings in your AI client. If the client already has other servers, keep their entries and add Pinax alongside them. Reload the client's configuration if it asks you to.
5. Start with a task that matches the permissions you granted. If reading is enabled, ask for a summary of a chapter. If drafting is enabled, ask the client to submit one proposed chapter with a title and body.
6. Review the draft in Pinax. On Mac, click **Add to Book** or **Discard**. On Windows, click **Review Draft**, then **Add Chapter and Disconnect** if you want to keep it.
7. Click **Disconnect** when you're done. When starting a new session or switching books, copy a fresh configuration into the client.

### What the client can do

| Permission | Mac | Windows |
| --- | --- | --- |
| Read | `list_chapters` lists chapter titles and `read_chapter` reads one chapter by number. | `read_book` returns the selected book's title, author and chapter text as captured when you enabled the session. Reconnect to share later edits. |
| Draft | `propose_draft` submits a title and body for review. | `propose_chapter` queues a title and body for review. |

A session accepts one pending draft at a time. Approving a draft appends a chapter to the selected book. Reading and draft submission are available according to the permissions you chose, and the tools operate on that selected book.

Pinax stores the library locally. If your AI client uses a cloud provider, the client can send text you paste or grant it permission to read to that provider. Disconnecting closes the Pinax session. Any text already sent to a provider is subject to that provider's terms and retention policy.

### If the client cannot connect

Check that the client supports **local** MCP servers, that the Pinax session is still active, and that the client has the configuration for that session. A missing read or draft tool usually means its permission was left unchecked. Disconnect, choose the permissions you need, then copy and reload the new configuration.

## Screenshots

<details>
<summary>See the Mac editor and print preview</summary>

![A sample manuscript in the Pinax chapter editor](media/screenshots/writing.webp)

![Print preview with a captioned image and a page footnote](media/screenshots/print.webp)

</details>

## More help

The website includes the [feature guide](https://pinax.qasra.org/features), [installation and activation help](https://pinax.qasra.org/help), and [AI setup](https://pinax.qasra.org/ai). Both installers and their checksums are in [GitHub Releases](https://github.com/Qasraf/Pinax/releases).
