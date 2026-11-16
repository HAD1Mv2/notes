# Ollama Note

## Install Ollama

In linux, run
``` bash
curl -fsSL https://ollama.com/install.sh | sh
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

