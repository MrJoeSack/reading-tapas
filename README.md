# 📚 Reading Tapas

A beautiful, lightweight reading list manager that serves you the smallest articles first. Because sometimes you need quick wins before tackling that 10,000-word deep dive.

## What's a Reading Tapas?

Like Spanish tapas, Reading Tapas gives you small portions first. Your reading list automatically sorts by article length, letting you knock out quick reads and build momentum before diving into longer pieces.

## Features

**Smart Sorting**
Articles automatically sort by word count (shortest first). Color-coded badges help you see what you're getting into: green for quick reads (<1000 words), blue for medium articles (1000-3000 words), orange for long reads (3000+ words).

**Auto-Fetch Metadata**
Just paste a URL and hit Enter. Reading Tapas fetches the article title and estimates word count automatically. No manual data entry.

**Clean Design**
Built with a sketch-card aesthetic using orange (#FF6B35), blue (#4A90E2), and green (#7FB069). Smooth animations and hover effects make managing your list feel effortless.

**Local & Private**
Everything runs in your browser. No servers, no tracking, no accounts. Your reading list saves to localStorage and never leaves your machine.

**Desktop-Ready**
Single HTML file that lives on your desktop. Double-click to launch in your browser. Add it to your dock or taskbar for instant access.

## Getting Started

1. Download `index.html` to your desktop (or anywhere you like)
2. Double-click to open in your browser
3. Paste article URLs and press Enter
4. Watch them sort by length automatically
5. Click articles to read, remove when done

## Quick Stats

The dashboard shows three helpful metrics: total articles in your list, total word count across all articles, and average article length. Use these to gauge your reading backlog at a glance.

## Export & Import

Your reading list saves automatically to browser localStorage. But localStorage is tied to the file path, so moving the HTML file creates a fresh list. Use export/import to migrate your data.

**Export**: Click "Export Reading List" to download a JSON file with all your articles. The filename includes the current date (e.g., `reading-tapas-2025-10-25.json`).

**Import**: Click "Import Reading List" and select a previously exported JSON file. The app validates the format and asks for confirmation before replacing your current list.

**Use Cases**: Backup your list, move the app to cloud storage (Dropbox, OneDrive), sync between computers, or share your reading list with others.

## Keyboard Shortcuts

- **Enter** in the URL input: Add article
- **Clear** button: Reset the input field if you paste a duplicate

## How It Works

Reading Tapas fetches each article page and parses the main content to estimate word count. It tries direct fetching first, falling back to a CORS proxy if needed. Microsoft Learn articles get special title cleanup to remove boilerplate text.

Word counts are estimates based on visible text in the main content area. They won't be perfect, but they're good enough for sorting.

## Browser Compatibility

Works in any modern browser (Chrome, Firefox, Edge, Safari). Requires JavaScript enabled and localStorage support.

## Privacy

Your reading list never leaves your computer. Everything stores in browser localStorage. No analytics, no tracking, no external services except when fetching article metadata.

## Use Cases

- **Morning Routine**: Knock out 3-5 quick articles before diving into work
- **Context Switching**: Got 10 minutes between meetings? Grab a quick read
- **Learning Sprints**: Build momentum with short articles before tackling technical docs
- **Research Projects**: Triage your sources and tackle the easy wins first

## License

MIT License - Copyright (c) 2025 Joe Sack Consulting LLC

See LICENSE file for details.

## Credits

Created by Joe Sack Consulting LLC. Built with vanilla JavaScript, no dependencies, no build process, just one HTML file.

## Contributing

Found a bug? Have an idea? Open an issue or submit a PR. Keep it simple, keep it lightweight.
