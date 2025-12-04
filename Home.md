# Who Xero Is For
Xero is made for developers who want to build Discord bots without the heavy Discord.js setup.  
It’s ideal for:
- Beginners who want simple, readable bot scripts  
- Developers who prefer instruction-style logic  
- People building quick prototypes or lightweight bots  

# What Xero Is
Xero is a scripting language that compiles `.xero` files into functional Discord.js bot code.  
It currently supports:
- `bot "NAME" uses "TOKEN"`
- `intents: ...`
- Commands (`command "name": reply "text"`)
- Events (`on ready`, `on message contains`)
- Sending messages to channels
- Slash command declarations

# Why Xero Exists
Xero removes Discord.js boilerplate and keeps bot logic clean.  
It was created to:
- Make bot development easier  
- Reduce setup time  
- Provide a beginner-friendly experience  
- Let developers focus on behavior, not structure  

# How Xero Works
1. Write a `.xero` script.  
2. Compile it: xero file.xero
3. The compiler generates `output.js`.  
4. Run the bot:

