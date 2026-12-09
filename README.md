# Ironquill Presets

Ready-made settings for using [Ironquill](https://ironquill.ai) models in SillyTavern and other roleplay apps.

Ironquill is a flat-rate AI service for roleplay, interactive fiction and long-form storytelling. These presets are tested on the models we host, so you can start writing instead of tuning settings.

> Ironquill hasn't launched yet. The presets here are what we use in testing and may change before launch.

## What's included

| Folder | What it's for |
| --- | --- |
| `sillytavern/gemma-4/` | Context and instruct templates for Gemma 4 models (Text Completion): `Ironquill-Gemma-4-Context.json` and `Ironquill-Gemma-4-Instruct.json` |
| `sillytavern/samplers/` | Sampler starting points for each hosted model: `Ironquill-Glistening-Gem-31B.json` |

Presets are **model-specific**. A Gemma 4 template only works with Gemma 4 models. Using the wrong template is the most common cause of broken or repetitive replies.

## Which mode should I use?

**Chat Completion:** you don't need these templates. Ironquill applies each model's own chat format for you. Just connect and pick a model.

**Text Completion:** you do need the matching templates. Import the ones for your model as described below.

## Installing in SillyTavern

1. Connect SillyTavern to Ironquill by following the setup guide on our website.
2. Open **AI Response Formatting** (the "A" icon).
3. Import the **context template** and **instruct template** from the folder for your model, select them, and turn on **Instruct Mode** (the power button next to Instruct Template). Importing a template doesn't turn it on.
4. Open **AI Response Configuration** (the sliders icon), import the sampler preset for your model, and select it.

### Gemma 4 models

Gemma 4 models are strict about their prompt format in Text Completion mode. Our Gemma 4 templates include two things older Gemma templates are missing:

- the start-of-text token at the beginning of the prompt
- the empty thinking section the model expects when thinking is turned off

Without these, Gemma 4 models produce "—" spam, loops or garbled replies.

## Sampler settings

The sampler presets are **starting points**; adjust them to taste. Where a model's creator recommends settings, we use them:

- **Glistening-Gem 31B:** the creator suggests **Min-P 0.05**. Raise Min-P a little if you see odd artifacts.

Thinking mode stays off for models whose creators advise against it.

## Troubleshooting

**"—" spam, loops, or the same word repeating:** you're in Text Completion mode with the wrong template. Use the templates for your model from this repo.

**The character forgets things from earlier in the chat:** your app may be sending only part of the chat. In SillyTavern, check the context size in AI Response Configuration. In Tavo, go to **More → Memory** and raise **Short-term memory length**; the default of 20 messages is low for roleplay.

**"Conversation is longer than your plan's context":** your app is sending more than your plan allows (32K on Standard, 64K on Plus). Lower the context size or message count in your app.

## Credits

Thanks to the creators of the models we host. Each model's page on our website links to its model card.

## License

These presets are released under the [MIT License](LICENSE). Use, change and share them freely, with Ironquill or anywhere else.

## Feedback

Found a setting that works better? Tell us in our [Discord](https://discord.gg/HKEPGuCpyW) or open an issue here.
