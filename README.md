# Sentiment Analysis Bot
# Files are Copied from Week 3 Traditional chatbot assignment to integrate with AI service
Traditional bot is buil using Microsoft opensource bot builder samples
I have initially built a traditional bot in the previous assignment
Now, the bot functionality will be expanded with AI service from MS Azure

## To try this sample

- Clone the repository
```bash
git clone https://github.com/rahulworkmail41-sudo/sentiment_analysis_bot.git
```
- Activate your desired virtual environment
- cd to the sentiment_analysis_bot folder
- In the terminal, type `pip install -r requirements.txt`
- Run your bot with `python app.py`

## Testing the bot using Bot Framework Emulator

[Bot Framework Emulator](https://github.com/microsoft/botframework-emulator) is a desktop application that allows bot developers to test and debug their bots on localhost or running remotely through a tunnel.

- Install the latest Bot Framework Emulator from [here](https://github.com/Microsoft/BotFramework-Emulator/releases)

### Connect to the bot using Bot Framework Emulator

- Launch Bot Framework Emulator
- File -> Open Bot
- Enter a Bot URL of `http://localhost:3978/api/messages`

## Interacting with the bot

Enter text in the emulator. The bot will respond with sentiment analysis.
