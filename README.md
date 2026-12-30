# 1 - Download LLMs *.gguf
**nomic-embeded-text**
https://huggingface.co/nomic-ai/nomic-embed-text-v1.5-GGUF/resolve/main/nomic-embed-text-v1.5.Q4_K_M.gguf

**qwen2.2-1.5b**
https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF/resolve/main/qwen2.5-1.5b-instruct-q4_k_m.gguf

# 2 - Configure .env files
```
LLM_MODEL_FILE=qwen2.5-1.5b-instruct-q4_k_m.gguf
EMBED_MODEL_FILE=nomic-embed-text-v1.5.Q4_K_M.gguf
```

# 3 - Run it

```
```

# 4 - Test if it runs
```
curl http://localhost:8080/v1/chat/completions -H "Content-Type: application/json" -d '{"messages":[{"role":"user","content":"say hi in 5 words"}]}'
{"choices":[{"finish_reason":"stop","index":0,"message":{"role":"assistant","content":"Hello there!"}}],"created":1798615091,"model":"/models/qwen2.5-1.5b-instruct-q4_k_m.gguf","system_fingerprint":"b13810-2bbde6cd1","object":"chat.completion","usage":{"completion_tokens":4,"prompt_tokens":35,"total_tokens":39,"prompt_tokens_details":{"cached_tokens":0}},"id":"chatcmpl-ywtLXSS8KiKKXoHmvAiwOdBucgqmK55a","timings":{"cache_n":0,"prompt_n":35,"prompt_ms":883.59,"prompt_per_token_ms":25.245428571428572,"prompt_per_second":39.61113185979923,"predicted_n":4,"predicted_ms":192.933,"predicted_per_token_ms":64.31099999999999,"predicted_per_second":15.549439442708092}}
```

**also check**
```
curl http://localhost:8081/v1/embeddings -H "Content-Type: application/json" -d '{"input":"hello"}'
{"model":"/models/nomic-embed-text-v1.5.Q4_K_M.gguf","object":"list","usage":{"prompt_tokens":3,"total_tokens":3},"data":[{"embedding":[0.013165040872991085,0.0009799990803003311,-0.18962398171424866,-0.01736539602279663,0.02180088870227337,0.03152253106236458,0.029548048973083496,-0.0018489452777430415,0.009773009456694126,-0.02022530883550644,-0.005
...

...
```

# 5 - Its ready to use

on http://localhost:8080 you should see something like this:

![alt text](image.png)