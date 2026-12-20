# Multimodal AI travel assistant with voice and images

A Gradio Blocks interface combines SQLite fare lookup, generated destination art and spoken responses.

[Read the notebook](main.ipynb)

## Try it

Ask for the price to Berlin. Check the $499 fare, listen to the synthetic voice and inspect the destination image. Run one session at a time because the audio path is shared.

## Setup

Copy `.env.example` to `.env` and fill in OPENAI_API_KEY. Keep this file local.

Use an activated Python 3.11 virtual environment in the repository root. Run the cells in order.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab main.ipynb
```

OpenAI requests may incur charges. Use non-sensitive inputs and check model access before running.

Fares are fixed sample values. There is no live booking service.

Image and speech calls require separate model access. Set IMAGE_MODEL to override the default image model.
