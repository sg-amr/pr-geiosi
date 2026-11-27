# geiosi

`geiosi`, meaning "grounding" in Greek, is a next-generation, truly open Runner of LLM Agent.

The purpose of `geiosi` is to make LLM grounded to our world. `geiosi` offers to you a layer for abstracting away knowledge in LLM, such as tokens, citations, APIs, and so on. `geiosi` includes a CLI for management and specifications of a lightweight protocol for linking `geiosi` to other existing software. You don't need to write a custom wrapper for `geiosi`!

## Why `geiosi`?

| Name | Open? | Dependent | Purpose |
| :--- | :---: | :---: | :--- |
| Cursor | ❌ |  | Coding |
| ClaudeCode | ❌ |  | Coding |
| Opencode | ⭕️ | 

// TODO


## Usage

Run command below when you start to use `geiosi` only one time.

```bash
geiosi --setup
```

This command will create a special directory for `geiosi` in a directory that depends on your environment.

- Linux / Mac OS: `~/.geiosi/`
- Windows OS: `C:\Users\<username>\.geiosi\`
