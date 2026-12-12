# Lab 12: LLM Agent Integration and Natural-Language Behavior

**Course:** ITAI 2374 | **Student:** Esbeide Ibarra | **Platform:** SunFounder PiDog V2, Raspberry Pi 5, Robot HAT

## Problem
Let a person talk to the PiDog in plain language and have a language model turn that into robot actions.

## Approach
Worked through the voice-activated GPT examples and studied the action/response JSON format the model uses to talk to the robot. Compared cloud models (ChatGPT-4o, Gemini, Grok) with local models in Ollama. Set up API access and mapped function calls to PiDog behaviors following the example structure.

## Results
PiDog held a basic spoken conversation and performed movements based on the LLM's responses.

## Code
This lab used the SunFounder PiDog example scripts, run on the robot's Raspberry Pi:

- [`20_voice_active_dog_gpt.py`](https://github.com/sunfounder/pidog/blob/main/examples/20_voice_active_dog_gpt.py)
- [`19_voice_active_dog_ollama.py`](https://github.com/sunfounder/pidog/blob/main/examples/19_voice_active_dog_ollama.py)
- [`18.online_llm_test.py`](https://github.com/sunfounder/pidog/blob/main/examples/18.online_llm_test.py)
- [`voice_active_dog.py`](https://github.com/sunfounder/pidog/blob/main/examples/voice_active_dog.py)

## How to run
On the Raspberry Pi, with the PiDog library installed (see the [course README](../../README.md#running-pidog-code)):

```bash
cd pidog/examples   # or pidog/basic_examples
# put your own API key in a local secret file, never in the repo
sudo python3 20_voice_active_dog_gpt.py
# or, fully local:
ollama pull llama3.2:3b && sudo python3 19_voice_active_dog_ollama.py
```

## Data
No dataset. The robot reads its own sensors live.

## What I learned / next steps
LLMs can act as the decision-making layer that picks robot actions. Cloud models are stronger, while local models avoid API keys and network delay. This carried into the local-AI patrol in ScoutDog.

## Files
- [Lab12_Writeup_Esbeide_Ibarra.pdf](Lab12_Writeup_Esbeide_Ibarra.pdf)
