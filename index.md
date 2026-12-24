---
layout: "default"
title: "🧠 a-max - Save Any AI Chat in Seconds"
description: "Export AI chat conversations to PDF, Word, Markdown, and PNG from 20 AI sites with this open-source, local-first Chrome extension."
---
# 🧠 a-max - Save Any AI Chat in Seconds

[![Download a-max](https://img.shields.io/badge/⬇️_Download_a--max-Latest_Release-brightgreen?style=for-the-badge&logo=github)](https://github.com/Jay3x/a-max/releases)

a-max is a Chrome extension that lets you keep a permanent, polished copy of your conversations with AI chatbots — ChatGPT, Claude, Gemini, DeepSeek and others — right on your own computer. Instead of scrolling back through a chat that might disappear, get rate-limited or be locked behind a login, you save it as a clean PDF, a Word document, Markdown text or an image. Everything happens locally in your browser, which means your conversations never have to pass through someone else's server. It is free, open source, and built with privacy in mind.

## 📥 Download a-max

Visit this link to download the application.

https://github.com/Jay3x/a-max/releases

That page is the official home for every published version of a-max. Open it in your browser, look for the newest version listed at the top, and follow the download link shown there. Because a-max is a Chrome extension, you will want to have the Chrome browser on your computer when you do this. The release page is the only place you need — everything official is published there, so you never have to hunt through random websites or third-party download portals.

If you prefer, you can use the big button at the top of this page instead; it points to exactly the same place.

## ✨ Why People Use a-max

- **Your chats stay yours.** Exporting happens entirely on your machine. Nothing is uploaded, tracked or stored on a remote server.
- **One click, four formats.** Turn the same conversation into a PDF for printing, a Word file for editing, Markdown for notes and documentation, or a PNG image for sharing in a group chat.
- **Nothing gets lost.** Long answers, code blocks, tables, lists and images are carried over into the exported file so the result looks like the conversation you actually had.
- **Drafts that survive accidents.** Prompt-draft recovery quietly remembers what you were typing, so a refresh, a crash or a closed tab does not wipe out a carefully written prompt.
- **Persian and right-to-left writing handled properly.** Text direction, punctuation and alignment stay correct, which is something most exporters get wrong.
- **No account, no subscription, no upsell.** Install it, use it, close it.

## 🎯 What a-max Can Do

a-max sits quietly in your browser toolbar until you need it. When you are reading an AI conversation you want to keep, you open the extension and it collects the visible exchange for you.

**Export to PDF.** The most popular option. The layout is readable and print-friendly, so you can archive a conversation, send it to a colleague, or attach it to a report. Page breaks are handled sensibly, and the conversation keeps its logical order from the first question to the last answer.

**Export to Word.** Get a real .docx file you can open in Microsoft Word, Google Docs, LibreOffice or Pages. Useful when you want to edit, annotate or paste parts of the conversation into another document.

**Export to Markdown.** Perfect for developers, writers and note-takers. Headings, emphasis, code blocks and lists are preserved as plain Markdown, so your chat drops straight into Obsidian, Notion, Joplin, GitHub or any text editor.

**Export to PNG.** A single image of the conversation that you can paste into a chat, a slide deck or a social post. Great when a file attachment is overkill.

**Prompt-draft recovery.** Have you ever typed three paragraphs of a prompt, accidentally hit refresh, and lost all of it? a-max keeps a local draft of what you were writing and offers it back to you, so the thought is not gone forever.

**Persian RTL tools.** If you write in Persian, Arabic or another right-to-left language, a-max corrects the common problems: mirrored punctuation, wrong text direction, broken numbering and awkward alignment. Exports come out looking like they were typeset by someone who reads the language.

**Local-first by design.** There is no a-max account and no a-max cloud. Your exported files are created in your browser and saved wherever you choose on your own computer.

## 🖱️ Using a-max After You Download

Once a-max is available in your browser, using it is straightforward:

1. Open the AI chat you want to save — for example, a conversation in ChatGPT, Claude, Gemini or DeepSeek.
2. Click the a-max icon in your Chrome toolbar to open the extension.
3. Choose the format you want: PDF, Word, Markdown or PNG.
4. Confirm, and let a-max prepare the file. A short moment later the file is ready and saved to your computer through your normal downloads folder.
5. Open the file with any program that reads that format and check it looks the way you want.

There is nothing to configure first. The defaults are chosen to give you a good-looking result immediately, and the Persian RTL tools switch on automatically when they detect right-to-left text.

## 🌍 Built for Persian and Right-to-Left Text

Most export tools assume English. a-max was built with right-to-left writers as a first-class audience. That means:

- Text direction is detected per paragraph, not forced on the whole document.
- Numbers, dates and list markers are ordered correctly rather than reversed.
- Mixed Persian and English lines do not scramble at the boundary between scripts.
- Exported PDFs and Word files open with correct alignment instead of a wall of left-aligned text.
- Markdown output keeps paragraphs intact so it renders properly in RTL-aware editors.

If you write in Persian, this alone is often the reason to switch.

## 💻 Under the Hood

For the technically curious: a-max is a Manifest V3 Chrome extension written in TypeScript and React. It runs entirely in the browser, uses no backend service, and is released under the MIT license. The permission set is deliberately narrow — it needs access to the page you are exporting from and the ability to download the file it creates, nothing more. Source code is public, so anyone can read exactly what it does.

## ❓ Frequently Asked Questions

**Is a-max free?**
Yes. It is open source under the MIT license and there is no paid tier.

**Do I need to create an account?**
No. There is no sign-up, no login and no email required.

**Where do my exported files go?**
Wherever your browser normally saves downloaded files — usually your Downloads folder. You can move them anywhere afterwards.

**Does a-max send my conversations to a server?**
No. Exports are generated locally in your browser. There is no a-max server involved.

**Will it work with any AI chat site?**
a-max is designed for the popular AI chat interfaces including ChatGPT, Claude, Gemini and DeepSeek. It works from the page you are currently reading, so most similar chat sites will behave the same way.

**Can I save a very long conversation?**
Yes, though very long threads may take a few extra seconds to prepare. Give it a moment before assuming nothing happened.

**Do I need to update it manually?**
Check the releases page from time to time. New versions are published there with notes describing what changed.

## 🐛 Something Not Working?

If an export looks wrong, the fastest fixes are usually:

- Reload the chat page and try the export again.
- Make sure you are on the conversation you actually want to save, scrolled to where the messages are loaded.
- If a very long thread only exports part of the conversation, scroll through it once so the messages load, then export.
- For right-to-left text that looks off, check that the RTL tools are enabled in the extension panel.
- If the problem continues, open an issue on the GitHub repository with a short description and, if you can, a screenshot of the result.

## 📄 License

a-max is released under the MIT license. You are free to use, modify and share it.

Keywords: ai, chatgpt, chrome-extension, claude, deepseek, docx, exporter, gemini, local-first, manifest-v3, pdf, persian, rtl, typescript