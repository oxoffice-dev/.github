<div align="center">

<img src="https://raw.githubusercontent.com/oxoffice-dev/oxoffice/main/assets/logo.svg" alt="oxoffice logo" width="112">

### Word, PowerPoint and Excel files in pure Rust

Read, write, edit, compare and render `.docx`, `.pptx` and `.xlsx`, from Rust, the command line, Python or JavaScript.
No Office, no LibreOffice, no conversion service.

**[Try it in your browser](https://oxoffice-dev.github.io/oxoffice/)**: the demo runs the library as WebAssembly, and your files never leave the page.

</div>

| Repository | What |
| --- | --- |
| [oxoffice](https://github.com/oxoffice-dev/oxoffice) | the library: Rust crates, the `oxoffice` command line, the `oxoffice` Python package and a JavaScript package (WebAssembly) attached to every release |
| [oxoffice-skills](https://github.com/oxoffice-dev/oxoffice-skills) | Word, PowerPoint and Excel skills for AI agents, built on oxoffice |

```bash
curl -fsSL https://github.com/oxoffice-dev/oxoffice/releases/latest/download/install.sh | sh
```

Every release ships checksums and a signed build provenance. oxoffice is a friendly fork of
[rdocx](https://github.com/tensorbee/rdocx), MIT licensed.
