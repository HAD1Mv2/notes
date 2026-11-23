- [Ollama Note](#ollama-note)
  - [Install Ollama](#install-ollama)
  - [Check availabel downloaded models](#check-availabel-downloaded-models)
  - [Run ollama](#run-ollama)
  - [Checking Ollama still running](#checking-ollama-still-running)
  - [Stop Ollama](#stop-ollama)
  - [Using HF Models](#using-hf-models)
    - [Download and Create Custom Ollama Model](#download-and-create-custom-ollama-model)
      - [Step 1. Download the GGUF model](#step-1-download-the-gguf-model)
      - [Step 2. Create a Modelfile](#step-2-create-a-modelfile)
      - [Step 3. Create the model in Ollama](#step-3-create-the-model-in-ollama)
      - [Step 4. Run your model](#step-4-run-your-model)
      - [Step 5. Verify your model](#step-5-verify-your-model)
    - [Alternative: Easier method!](#alternative-easier-method)
  - [Ollama command list](#ollama-command-list)


# Ollama Note

## Install Ollama

In linux, run
``` bash
curl -fsSL https://ollama.com/install.sh | sh
```

## Check availabel downloaded models

``` bash
ollama list 
# or 
ollama ls

```

## Run ollama

``` bash
# To run Ollama, in Terminal run
ollama

# To run a model
ollama run <MODEL_NAME>

# For ex. running model smollm2:135m
ollama run smollm2:135m
```

## Checking Ollama still running

``` bash

# Check loaded model
ollama ps
```

to check using browser, open `http://localhost:11434`

## Stop Ollama

``` bash
# To unloading model
ollama stop <model_name>

# Stopping the Ollama Background Server
sudo systemctl stop ollama
# or
sudo service ollama stop
```


## Using HF Models

### Download and Create Custom Ollama Model

We can use `qwen2.5-3b-instruct-q4_k_m.gguf` from Hugging Face with Ollama.

The easiest way is to download the GGUF file and create a custom Ollama model using a `Modelfile`.

We don't need to convert the GGUF file or train anything. Ollama can import GGUF models directly.

#### Step 1. Download the GGUF model

Your target model is:

- Repository: [Qwen/Qwen2.5-3B-Instruct-GGUF](<https://huggingface.co/Qwen/Qwen2.5-3B-Instruct-GGUF?utm_source=chatgpt.com>)
- File: `qwen2.5-3b-instruct-q4_k_m.gguf`

We can download it from the Hugging Face repository.

Alternatively, using Python's Hugging Face CLI:


```bash
pip install -U huggingface_hub
```

Then download the specific file:


```bash
hf download Qwen/Qwen2.5-3B-Instruct-GGUF \
  qwen2.5-3b-instruct-q4_k_m.gguf \
  --local-dir ./qwen-model
```

After downloading, your directory should look like this:


```text
qwen-model/
└── qwen2.5-3b-instruct-q4_k_m.gguf
```

#### Step 2. Create a Modelfile

Inside your `qwen-model` directory, create a file named exactly:

text

```text
Modelfile
```

No `.txt` extension.

Put this content inside:


```dockerfile
FROM ./qwen2.5-3b-instruct-q4_k_m.gguf

PARAMETER temperature 0.7
PARAMETER top_p 0.8
PARAMETER top_k 20
```

A `Modelfile` tells Ollama which model to load and which inference parameters to use.

The `FROM` instruction points to your downloaded GGUF file.

The parameters are optional.

#### Step 3. Create the model in Ollama

Open the terminal and navigate to the directory containing both files:

```bash
cd qwen-model
```

Run:

```bash
ollama create qwen2.5-3b-q4km -f Modelfile
```

Ollama will import the GGUF file and register it under the name `qwen2.5-3b-q4km`.

This might take a little while.

Official documentation: [Ollama – Importing Models](<https://docs.ollama.com/import?utm_source=chatgpt.com>).


#### Step 4. Run your model

Once the creation finishes, execute:

```bash
ollama run qwen2.5-3b-q4km
```

We should see an interactive prompt:

```text
>>> Hello! Who are you?
```

Try asking:

```text
>>> Explain what a Large Language Model is.
```

Congratulations\! You're now running your downloaded Qwen GGUF model through Ollama.

#### Step 5. Verify your model

We can check whether Ollama registered your model:


```bash
ollama list
```

We should see something similar to:


```text
NAME                  ID          SIZE
qwen2.5-3b-q4km       xxxxxxxx    2.1 GB
```

### Alternative: Easier method\!

Interestingly, we might not need to download the GGUF file manually at all.

The Qwen Hugging Face repository provides an Ollama-compatible command:


```bash
ollama run hf.co/Qwen/Qwen2.5-3B-Instruct-GGUF:Q4_K_M
```

This lets Ollama retrieve the model directly from Hugging Face.


## Ollama command list

- `/bye`: Quit ollama
- `/show info`: Show running model informations.
- 