# Let Your LLM Describe, Not Decide

Classifying houses from photos with `gpt-4o-mini`, two ways:

1. **Decide:** ask the model for the class directly (High / Medium / Low / Invalid).
2. **Describe:** ask the model only for house attributes from a fixed list of options, then let a plain Python rule decide the class.

On four public sample photos, the "decide" prompt matched our own judgment once. The "describe + rule" approach matched all four, including an empty, run-down house that the first prompt called "Good" and rated Low.

📖 Article: [Let Your LLM Describe, Not Decide](https://medium.com/@alvansaid/let-your-llm-describe-not-decide-81797e662644)

## What's inside

- `House_Potential_Analysis_with_GPT_4o_Mini.ipynb`: both prompts, the classification rule, and the outputs we recorded for each photo.

## How to run

1. Install the requirements:

   ```bash
   pip install -r requirements.txt
   ```

2. Set your API key as an environment variable (never paste it into the notebook):

   ```bash
   export OPENAI_API_KEY="your-key"
   # Optional, for an OpenAI-compatible provider:
   export OPENAI_BASE_URL="https://your-provider/v1"
   ```

3. Download the photos from the links below into a `photos/` folder. Rename them to match the file names in the notebook's `image_path` lines (for example `pexels-tomfisk-3245120.jpg`), or edit `image_path` to match your files. Then run the notebook.

## Sample photos

The photos are public stand-ins, not real survey data, so they aren't included in this repo. Download them from:

- [Photo by Tom Fisk on Pexels](https://www.pexels.com/photo/assorted-clothing-3245120/)
- [Photo by purwanto budi santoso on Pexels](https://www.pexels.com/id-id/foto/rumah-28438829/)
- [Photo by el jusuf on Pexels](https://www.pexels.com/photo/charming-colonial-house-in-lush-indonesian-setting-36557809/)
- [Photo by Angga Saputra on Unsplash](https://unsplash.com/id/foto/rumah-putih-dan-coklat-dengan-atap-merah-8Sb8d8NTA2I)

## Caveats

Four photos is a small test. It shows the pattern, not a benchmark. Try it on your own labeled data before you rely on it.

## Author

Alva Andhika Sa'id · [LinkedIn](https://www.linkedin.com/in/alvansaid/) · [alvansaid.github.io](https://alvansaid.github.io/)
