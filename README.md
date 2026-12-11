
    
"""A simple AI chatbot for your terminal, powered by Claude.

Setup:
    pip install anthropic
    export ANTHROPIC_API_KEY="your-key-here"   # get one at console.anthropic.com
    python chatbot.py

Commands while chatting:
    /reset   clear the conversation
    /quit    exit
"""

import anthropic

MODEL = "claude-sonnet-5-5"
SYSTEM_PROMPT = (
    "You are a friendly, concise assistant. "
    "Give clear answers and ask a short question if you need more detail."
)

client = anthropic.Anthropic()  # reads ANTHROPIC_API_KEY from the environment


def main():
    history = []
    print("Chatbot ready. Type /reset to clear, /quit to exit.\n")

    while True:
        try:
            user_input = input("You: ").strip()
        except (EOFError, KeyboardInterrupt):
            print()
            break

        if not user_input:
            continue
        if user_input == "/quit":
            break
        if user_input == "/reset":
            history = []
            print("Conversation cleared.\n")
            continue

        history.append({"role": "user", "content": user_input})

        try:
            print("Bot: ", end="", flush=True)
            reply = ""
            with client.messages.stream(
                model=MODEL,
                max_tokens=1000,
                system=SYSTEM_PROMPT,
                messages=history,
            ) as stream:
                for text in stream.text_stream:
                    print(text, end="", flush=True)
                    reply += text
            print("\n")
            history.append({"role": "assistant", "content": reply})
        except anthropic.APIError as e:
            print(f"\n[Error: {e}]\n")
            history.pop()  # drop the failed message so you can retry


if __name__ == "__main__":
    main()
