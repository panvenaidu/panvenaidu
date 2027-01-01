# Panvee Naidu

I’m a computer science student at SRM University–AP. I build native macOS apps and web tools, and my undergraduate research explores how machine learning models use text and images together.

**[Portfolio and résumé](https://panveedev.vercel.app/)**

## Selected projects

### Nivo

A native macOS launcher that brings back the full-screen app grid and four-finger trackpad pinch on macOS Tahoe. Built with SwiftUI and AppKit.

[Source code](https://github.com/panvenaidu/Nivo) · [Download the latest release](https://github.com/panvenaidu/Nivo/releases/latest)

### Multimodal Fake News Detection

An undergraduate research project comparing title-only, image-only and combined models on the six-class Fakeddit benchmark. Our best model, BERT-base with DeiT III, reached **90.73% accuracy on the held-out test set**.

[Source code and results](https://github.com/panvenaidu/Fake-News-Detection) · [Research site](https://urop-research-project.vercel.app/)

### Valorix

A VALORANT companion that lets players search agents, maps and weapons, log matches and track win rate and kill/death ratio. Matches are saved to a private account, so they show up on any device you sign in on.

[Source code](https://github.com/panvenaidu/valorix) · [Live demo](https://playvalorix.vercel.app/)

## Open source

Merged fixes in widely used developer tools:

- **[highlight.js](https://github.com/highlightjs/highlight.js)**, syntax highlighter for the web
  - Ruby: regular expressions after keywords like `when`, `if` and `return` are no longer read as division ([#4810](https://github.com/highlightjs/highlight.js/pull/4810))
  - Python: support for type parameters and the `type` statement from Python 3.12 ([#4808](https://github.com/highlightjs/highlight.js/pull/4808))
- **[Black](https://github.com/psf/black)**, Python code formatter
  - Lines that end with a comment no longer get split in the wrong place, in preview mode ([#5976](https://github.com/psf/black/pull/5976))
- **[Blood Browser](https://github.com/context-dot-dev/blood-browser)**, headless browser written in Blood
  - Check marks and labels in comparison tables keep their meaning in Markdown output ([#1099](https://github.com/context-dot-dev/blood-browser/pull/1099))

## Tech stack

- **macOS** · Swift, SwiftUI, AppKit
- **Web** · TypeScript, JavaScript, React, Next.js, Tailwind CSS, Vite
- **Machine learning** · Python, PyTorch, Jupyter
