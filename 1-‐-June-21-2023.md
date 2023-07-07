# Recording

https://www.youtube.com/watch?v=1dSl_LzzmZY

# Recap

## What is Dashboard?

### Dashboard is a control center for Hummingbot instances

- Streamlit framework
- Docker Compose
- Multiple dashboards with different purposes
    - Launch and manage bots
    - Analyze bot performance
    - Utility dashboards: inspecting data, adding config files

### Community project model

- Ideal community project because each Streamlit dashboard is its own page/folder
- Each dashboard page can have 1-2 people focused on it
    - Development, design, user testing
- Foundation will set overall standards and create bounties for well-defined tasks

## Roadmap

### Beta (2023)

- Framework: StreamLit
- Mentality: we will likely throw away this code!
- Goals
    - Build the FTUX experience below
    - Define standards and documentation
    - Get user feedback from the community

### Production (2024-)

- Framework: Dash?
- Incorporate beta learnings into re-built solution

## Beta Goal

Describe what a user setting up Hummingbot should experience:

1. Install Docker Compose
2. Run `docker compose up -d`
3. Dashboard launches at https://localhost:8501/
4. Land on **Bot Orchestration** page and clicks “Launch bot”
5. See waiting spinner as images are pulled
6. Market making bot starts in paper trading mode and displays `status`
7. Go to **Strategy Performance - Market Making** dashboard:
    1. Can see real-time performance using bot data (candles, trades, order book)
    2. Can change bot parameters and have them take effect immediately
    3. Attach to the bot
8. Use other dashboards that help you:
    1. Analyze performance for other strategy types
    2. Download historical data
    3. Generate and load strategy/script files
    4. Perform research

## Logistics

- Chat in **#dashboard-group** private channel
    - After you are added to that channel, please introduce yourself, what strategy types you are interested in working on, and your skillset / technical backgrounds
- Publish updates and get feedback from community in **#dashboard** public channel
- Bi-weekly public meeting on Discord #community-video-calls

## Next steps

- Foundation team focuses on defining standards and core development tasks
- Community members form teams focused on specific dashboard pages