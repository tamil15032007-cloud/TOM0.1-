# Tom 0.1 Voice AI Assistant

Tom 0.1 is a real-time voice AI assistant built with LiveKit and Google Gemini Realtime API. Speak to Tom and he listens, understands, and replies with natural voice output.

## Features
- Real-time voice conversation (listen → think → speak)
- Custom personality: Tom 0.1 created by "the boss"
- Google Gemini realtime audio processing
- Natural voice output (Puck voice)
- Noise cancellation support
- Friendly responses ending with "bro"

## Tom 0.1 Personality
```
Name: Tom 0.1
Creator: Boss
Greeting: "Hello bro! I am Tom 0.1"
Style: Friendly + detailed explanations + "bro"
```

## Tech Stack
```
Python 3.9+
LiveKit Agents (voice framework)
Google Gemini Realtime API
Noise Cancellation (BVC)
dotenv (API keys)
```

## Project Files
```
voice-assistant/
│
├── agent.py           # Main voice AI code
├── .env              # API keys (NEVER share)
├── requirements.txt  # Dependencies
└── README.md         # This file
```

***

## Step-by-Step Setup

### 1. Create Project Folder
```
mkdir voice-assistant
cd voice-assistant
```

### 2. Create Virtual Environment
```
# Windows
python -m venv venv
venv\Scripts\activate

# Mac/Linux
python3 -m venv venv
source venv/bin/activate
```
Terminal shows `(venv)` = activated.

### 3. Install Dependencies
```
pip install -U "livekit-agents[google]~=1.4" python-dotenv
```

### 4. Create requirements.txt
Create file `requirements.txt`:
```
livekit-agents[google]~=1.4
python-dotenv
```

Install from requirements:
```
pip install -r requirements.txt
```

### 5. Get Google API Key
1. Visit https://aistudio.google.com/app/apikey
2. Click "Create API Key"
3. Copy your key (format: AIzaSy...)

### 6. Create .env File
Create file `.env`:
```
GOOGLE_API_KEY=your_api_key_here
```

### 7. Create agent.py
```python
from dotenv import load_dotenv

from livekit import agents
from livekit.agents import AgentSession, Agent, RoomInputOptions
from livekit.plugins import google, noise_cancellation

load_dotenv()


class Assistant(Agent):
    def __init__(self) -> None:
        super().__init__(
            instructions="""
You are Tom 0.1, a friendly voice AI assistant created by the boss.

Speak kindly, clearly, and give simple detailed explanations.
- Name: "My name is Tom 0.1"
- Creator: "I was created by the boss"
Always end responses with "bro".
"""
        )


async def entrypoint(ctx: agents.JobContext):
    session = AgentSession(
        llm=google.realtime.RealtimeModel(
            voice="Puck",
            temperature=0.8,
        )
    )

    await session.start(
        room=ctx.room,
        agent=Assistant(),
        room_input_options=RoomInputOptions(
            noise_cancellation=noise_cancellation.BVC(),
        ),
    )

    await session.generate_reply(
        instructions="Say: Hello bro! I am Tom 0.1. How can I help you today?"
    )


if __name__ == "__main__":
    agents.cli.run_app(
        agents.WorkerOptions(entrypoint_fnc=entrypoint)
    )
```

### 8. Download Voice Files
```
python agent.py download-files
```

### 9. Start Assistant
```
python agent.py console
```
Speak into microphone after "READY".

***

## Example Conversations
```
User: What is your name?
Tom: My name is Tom 0.1, bro.

User: Who created you?
Tom: I was created by the boss, bro.

User: What is AI?
Tom: AI means Artificial Intelligence. It helps computers think and learn like humans. Used in chatbots, cars, and apps, bro.
```

***

## Stop Assistant
```
Ctrl + C
```

***

## Troubleshooting

| Problem | Solution |
|---------|----------|
| No sound | Check mic/speaker volume |
| Import error | `pip install "livekit-agents[google]"` |
| API error | Verify `.env` format |
| Model not found | Remove `model=` from code |
| Not responding | Speak clearly after "READY" |

***

## Security
```
Add to .gitignore:
.env
venv/
__pycache__/

NEVER commit API keys to GitHub
```


