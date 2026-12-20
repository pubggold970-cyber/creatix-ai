# CREATIX AI

A standalone mobile-first website/PWA starter for CREATIX AI. This repository is separate from PBO and Punjab BGMI Champions.

## Included
- Responsive creative workspace
- Text-to-video prompt interface
- Photo selection and preview
- Local video preview
- Installable web-app manifest and basic offline caching

## Not enabled yet
Real AI video generation is not connected. Text-to-video and image-to-video require a provider with a secure server-side integration. Keep API keys on the server, never in public frontend code. The full timeline editor, audio mixing, transitions and HD export are also future development work.

## Publish with GitHub Pages
In the repository, open **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/(root)**, then save. After GitHub finishes deploying, the website URL will be `https://pubggold970-cyber.github.io/creatix-ai/`.


## Free open-source model experiment

A Google Colab notebook is available at [notebooks/CREATIX_AI_Free_Model_Test.ipynb](notebooks/CREATIX_AI_Free_Model_Test.ipynb). Open the notebook in GitHub and choose **Open in Colab** (or upload it to Colab). It checks GPU memory before downloading the Wan 2.2 TI2V-5B model.

**Important limits:** this is a temporary personal experiment, not a live website backend. The official Wan 2.2 instructions specify at least 24 GB GPU VRAM for the 720p TI2V-5B setup. Free Colab GPU access is not guaranteed, so the notebook stops if the available GPU is below that threshold. A permanent public generation service will need reliable compute and a secure backend.
