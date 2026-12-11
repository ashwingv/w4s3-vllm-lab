## **Assignment**

Assignment 5 (build and deploy your own vLLM chat assistant) is the next item in this module. Submit it there. Due Wed 20 Jan 2027\.

✍️

# Assignment 5: Build and deploy your own vLLM chat assistant

vLLM & SGLang Engineering, after Session 3\. Due Wed 20 Jan 2027, 11:59 PM IST. If you need more time, message Sreedath on Discord.  
In Session 3 we served the PageTurn help desk with vLLM on a Modal GPU: tool calls, LoRA adapters, multi-turn chat and the server's metrics. At the end of the lecture I showed a small chat website built on the same setup. In this assignment you build your own version of it and put it on the internet, so that anyone in the course can open it, paste their own Modal token and chat with your assistant.  
It does not have to be a bookshop help desk. Pick any idea you like, and make it as interesting as you can.

## What your website must do

> > 1. Run on vLLM, on the visitor's Modal GPU. The visitor pastes their own Modal token ID and secret. Your website starts a GPU on Modal with that token, starts the vLLM server there, and shows when the server is ready. Never put your own Modal token in the website.  
> > 2. Multi-turn chat. A chat box where the visitor sends a message, gets a reply, and continues the conversation. The model must see the earlier turns.  
> > 3. Tool calls. The model must be able to call at least one tool (a function), for example looking up an order, a product, the weather or a database row. The tool can run in your backend or in the browser. The answer the visitor reads must use the tool's result.  
> > 4. LoRA adapters. Serve the base model plus at least one LoRA adapter with \--enable-lora, and let the visitor choose the base model or an adapter for their chat.  
> > 5. Metrics on screen. For each reply, show at least the time to first token (TTFT), the inter-token latency and the tokens per second. You can measure these in your code while the reply streams, or read them from vLLM's /metrics endpoint.  
> > 6. A stop button. The visitor can stop the GPU, and the GPU also stops by itself after some minutes with no activity, so nobody pays for a forgotten GPU.

## Choosing a model and adapters

You do not need to train anything. This course is about serving, so pick a base model and LoRA adapters that already exist on Hugging Face. Two combinations we know work on a T4:

> > * Qwen/Qwen3-0.6B with the adapters vllm-project/self\_cognition\_Alice, vllm-project/self\_cognition\_Bob and phh/Qwen3-0.6B-TLDR-Lora (the Session 3 lab). Tool calls work with \--enable-auto-tool-choice \--tool-call-parser hermes.  
> > * Qwen/Qwen2.5-1.5B-Instruct with the adapters mahdi2020/qwen2.5-1.5B-ecommerce-lora-fine-tuned and Ompatil19/SupportLM\_V1.0.2 (the Session 4 lab).

Any other model is fine. Check three things before you build on it: the adapter was trained for that exact base model, its rank is not above your \--max-lora-rank, and vLLM has a tool call parser for that model family. If a model or adapter is gated on Hugging Face, you also need a Hugging Face token.

## Hosting

Host the website for free, for example on a free Railway account, Render or Vercel. Only the website runs there; the GPU work runs on the visitor's Modal account.

## Keep tokens safe

A Modal token works like a password for someone's Modal account.

> > * Send the token only to Modal. Do not write it to logs, files or a database on your server.  
> > * If you offer "remember my token", keep it only in the visitor's own browser.  
> > * When you test, set a low monthly spending limit in your Modal settings (under \$10), and create a fresh token. Delete it as soon as you finish testing, and immediately if you think it was exposed.  
> > * Never post a token on Discord, in your code or in a screenshot.

## Tips

> > * Use your coding agent (Claude Code, Codex, Antigravity or another) for the building. Only the result counts.  
> > * The Session 3 lab already has working cells for starting vLLM, tool calls, adapters and reading metrics. Start from those.  
> > * Start the vLLM server once and keep it running while the visitor chats. Starting it takes a few minutes, so show progress.  
> > * Small models do not always decide well when to call a tool. If the model skips the tool, try a clearer system prompt, a clearer tool description, or tool\_choice="required" for the first step and then "auto" to let it answer from the tool's result.

## What to submit

A short write-up (PDF or Markdown) with:

> > 1. the link to your deployed website (also share it in the course Discord so classmates can try it),  
> > 2. the link to your code repository,  
> > 3. which base model and adapters you used, and why,  
> > 4. what your tool does, with one screenshot of a chat where the model called it and used the result,  
> > 5. one screenshot showing the metrics for a reply, and the GPU you measured on,  
> > 6. two or three sentences on how your website keeps the visitor's Modal token safe.

Submit it here as a PDF or Markdown file.  
