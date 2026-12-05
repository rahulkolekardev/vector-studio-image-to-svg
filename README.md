<p align="center">
  <a href="https://ocrmatrix.com/templates/vector-studio?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=vector_studio_showcase">
    <img src="https://ocrmatrix.com/media/ocrmatrix-square.svg" width="64" height="64" alt="OCR Matrix">
  </a>
</p>

<h1 align="center">Vector Studio</h1>
<p align="center"><strong>Image-to-SVG Starter Kit</strong></p>
<p align="center">A React workspace and FastAPI service for redrawing PNG and JPEG artwork as editable SVG with Baidu Unlimited-SVG.</p>

<p align="center">
  <a href="https://ocrmatrix.com/templates/vector-studio?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=vector_studio_showcase"><img src="https://img.shields.io/badge/OCR%20Matrix-Buy%20for%20US%249-6d3cf0?style=for-the-badge" alt="Buy the starter kit for US$9 on OCR Matrix"></a>
  <a href="https://huggingface.co/spaces/akhaliq/Unlimited-SVG-ZeroGPU"><img src="https://img.shields.io/badge/Hugging%20Face-Try%20the%20model-f5b942?style=for-the-badge" alt="Try the model on Hugging Face"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-149eca" alt="React 18">
  <img src="https://img.shields.io/badge/API-FastAPI-009688" alt="FastAPI">
  <img src="https://img.shields.io/badge/Inference-PyTorch-ee4c2c" alt="PyTorch">
  <img src="https://img.shields.io/badge/Output-Editable%20SVG-6d3cf0" alt="Editable SVG output">
</p>

<p align="center">
  <a href="https://ocrmatrix.com/templates/vector-studio?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=vector_studio_showcase"><img src="https://ocrmatrix.com/media/templates/vector-studio/workspace.webp" width="940" alt="Vector Studio showing a raster mountain illustration and its editable SVG side by side"></a>
</p>
<p align="center"><sub>Vector Studio showing Baidu’s bundled example.</sub></p>

## Explore the workflow

| Start with an image | Inspect the result | Export the SVG |
| --- | --- | --- |
| Choose a PNG or JPEG and select a tracing style. | Watch source and preview updates during inference, then compare the SVG with the original. | Copy editable markup or download the validated SVG file. |

Use the studio to explore how logos, illustrations, and diagrams translate into editable vector art. Review small text and precise geometry before using the output in production.

## What the starter kit includes

- **React workspace** with sample selection, side-by-side preview, and an SVG source view.
- **FastAPI inference service** with streaming responses, cancellation, and health checks.
- **Reproducible setup** with a pinned Hugging Face model revision, model download helper, smoke test, and benchmark scripts.
- **SVG validation and cleanup** before final export.

The local setup targets Linux and a BF16-capable NVIDIA GPU with compatible CUDA drivers. The initial setup downloads the model from Hugging Face.

<details>
  <summary><strong>See the SVG source view</strong></summary>
  <br>
  <img src="https://ocrmatrix.com/media/templates/vector-studio/svg-source.webp" width="940" alt="The source panel shows the editable SVG markup for the sample image">
</details>

## Availability

Vector Studio v1.0.0 is available for **US$9 one-time**. Buy through OCR Matrix and download the React and FastAPI source, setup guide, sample images and commercial licence through Gumroad. This repository remains a showcase and contains no application source.

**[Buy Vector Studio on OCR Matrix →](https://ocrmatrix.com/templates/vector-studio?utm_source=github&utm_medium=referral&utm_campaign=vector_studio_showcase)**

## Model and sample credits

Vector Studio uses Baidu’s Unlimited-SVG model. Baidu publishes the upstream model under the MIT licence. The raster input and SVG output shown above are from Baidu’s bundled example.

[Model card](https://huggingface.co/baidu/Unlimited-SVG) · [Upstream licence](https://github.com/baidu/Unlimited-SVG/blob/main/LICENSE) · [Sample attribution](https://ocrmatrix.com/media/templates/vector-studio/baidu-sample-license.txt)
