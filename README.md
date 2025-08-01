# **FLUX.1-Comparator-Krea-Dev**

This document provides a detailed overview of the FLUX.1-Comparator-Krea-Dev application, a tool designed for comparing two distinct text-to-image generation models from the FLUX.1 series.

## Overview

The FLUX.1-Comparator-Krea-Dev application, available on GitHub, facilitates a side-by-side comparison of two powerful image generation models: `flux.1-dev-merged` and `flux.1-krea-merged-dev`. This tool is implemented using Gradio, providing a user-friendly interface for generating and evaluating images from text prompts.

## Models

The application integrates two specialized models, each with unique characteristics and capabilities.

### flux.1-dev-merged

This model is a fusion of `black-forest-labs/FLUX.1-dev` and `black-forest-labs/FLUX.1-schnell`. To enhance its realism capabilities, it is augmented with the `strangerzonehf/Flux-Super-Realism-LoRA` LoRA (Low-Rank Adaptation) model. The trigger word for activating this advanced realism is "Super Realism".

### flux.1-krea-merged-dev

This model is a combination of `black-forest-labs/FLUX.1-dev` and `black-forest-labs/FLUX.1-Krea-dev`. It utilizes a `AutoencoderTiny` from `madebyollin/taef1` for efficient image decoding and a more powerful `AutoencoderKL` for the final image generation, which is a part of the `prithivMLmods/Flux.1-Krea-Merged-Dev` repository.

## Features

The application provides a comprehensive set of features for controlling the image generation process.

### User Interface

The interface is built with Gradio and includes the following components:

*   **Model Selection**: A radio button to choose between the `flux.1-krea-merged-dev` and `flux.1-dev-merged` models.
*   **Prompt Input**: A text box for entering the desired image description.
*   **Image Gallery**: A space to display the generated images.
*   **Advanced Options**: An accordion section that reveals more granular controls.

### Generation Parameters

Users can fine-tune the image generation process with the following parameters:

*   **Quality Style**: For the `flux.1-dev-merged` model, users can select from predefined styles such as "3840 x 2160", "2560 x 1440", "HD+", and "Style Zero".
*   **Negative Prompt**: An option to specify elements to be excluded from the generated image (for `flux.1-dev-merged` only).
*   **Seed**: A slider to set the random seed for reproducibility, with an option to randomize it.
*   **Image Dimensions**: Sliders to control the width and height of the output image, ranging from 512 to 2048 pixels.
*   **Guidance Scale**: A slider to adjust how closely the generated image adheres to the prompt.
*   **Inference Steps**: A slider to control the number of steps in the diffusion process.
*   **Number of Images**: A slider to specify the number of images to generate.
*   **Zip Images**: A checkbox to enable the creation of a zip file containing the generated images.

### Output Information

After generation, the application displays the following information:

*   **Seed Used**: The seed value that was used for the generation.
*   **Generation Time**: The time taken to generate the image(s) in seconds.
*   **Download ZIP**: A link to download the zip file if the corresponding option was selected.

## How to Use

1.  **Select a Model**: Choose either `flux.1-krea-merged-dev` or `flux.1-dev-merged`.
2.  **Enter a Prompt**: Describe the image you want to create in the prompt box.
3.  **Adjust Options (Optional)**: Expand the "Additional Options" to customize the generation parameters.
4.  **Generate**: Click the "Run" button to start the image generation process.
5.  **View and Download**: The generated image(s) will appear in the gallery. If you selected the zip option, a download link for the zip file will also be provided.
