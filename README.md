# EPUB Imager

A single-file web app that illustrates stories and EPUB books with AI-generated images. Open it in a desktop browser; there is nothing to build or install.

## Features

- **Projects:** create, rename, delete, snapshot, export and import projects and settings.
- **Story analysis in phases** (powered by a local LLM):
  1. Identify characters and their alternative names
  2. Describe each character's usual appearance and clothing
  3. Identify locations
  4. Describe each location
  5. Describe scenes
  6. Choose the scene to illustrate and write the image prompt
- **Optional style extraction:** detect the narrative style and apply it to all images.
- **Portraits and places:** generate character portraits and location images, one by one or all at once.
- **Scene illustrations:** choose how often (in words) an image is inserted, and regenerate any of them.
- **Book extras:** cover, and a character and location gallery linked from the table of contents.
- **Import** `.epub` or `.txt`, **export** EPUB, with preview and a per-project image gallery.
- **Transparency:** editable prompts, and a debug view showing prompts sent and LLM responses.

## Requirements

- A modern desktop browser
- An internet connection to load [JSZip](https://stuk.github.io/jszip/) (needed for EPUB import and export)
- A language model server with an OpenAI-compatible `/v1/chat/completions` API, such as [LM Studio](https://lmstudio.ai)
- An image engine: [ComfyUI](https://github.com/comfyanonymous/ComfyUI), Automatic1111, an OpenAI-compatible images API, or Pollinations (online, selected by default)
- Models are **not included**

## Quick start

1. Download `epub-imager.html` and open it in your browser.
2. In LM Studio, start the server and turn on **Enable CORS**. If you use ComfyUI, start it with `--enable-cors-header`. Automatic1111 needs `--api` and `--cors-allow-origins`.
3. Choose the engines in the settings and use the **Test** buttons.
4. Create a project and import your text.
5. Run the analysis phases, review the results and generate the images.
6. Preview and export the EPUB.

## Privacy

Projects are stored in your browser (IndexedDB). Image prompts, which may contain details of your story, are sent to the image engine you select. **The default engine, Pollinations, is a third-party online service.** For local processing, choose ComfyUI or Automatic1111 and a local language model.

Exported project and settings files **include any API keys you entered**. Do not share them without removing the keys.

## Legal notes

- **Books:** only process texts that you own the rights to, that are in the public domain, or that you are otherwise legally allowed to adapt. Do not distribute illustrated copies of copyrighted books without permission.
- **Models:** no models are distributed with this project. Each model has its own license, and some (for example FLUX.1 [dev]) restrict commercial use of the model. Check them before use.
- **Generated content:** output is AI-generated and may be inaccurate or inappropriate. You are responsible for what you generate and share.
- This project is not affiliated with ComfyUI, Automatic1111, LM Studio, Pollinations or any model provider.

## Contributing

Issues and pull requests are welcome.

## License

[MIT](LICENSE). JSZip is loaded from a CDN and is available under the MIT license (or GPLv3).
