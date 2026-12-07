# Twitch Timestamp Grabber

A tool that helps you get a twitch live stream's timestamp of the current moment. It grabs the VOD link (with the `t` parameter with the timestamp).

Watch a **demonstration video** of the tool and read **case study of the tool** at [My Website - Twitch Timestamp Grabber](https://rajidev.com/projects/twitch-timestamp-grabber)

## Run locally

### Prerequisites

- .NET (9.0 or higher)

### Steps to run

1. Clone the project

```bash
git clone https://github.com/rajibul-dev/twitch-timestamp-grabber.git
```

2. Navigate to the project directory

```bash
cd twitch-timestamp-grabber/TwitchTimestampGrabber
```

3. Create a `.env` file in the `/TwitchTimestampGrabber` directory and add your Twitch API credentials. Create your Twitch App from the [Twitch Developer Portal](https://dev.twitch.tv/console/apps). Follow the variables in the `.env.example` file and fill them in on your `.env` file. (You can add the target channel name in the `.env` file as well.)

4. Run the project from `/TwitchTimestampGrabber` directory

```bash
dotnet run
```

Or with the target channel as an environment variable

```bash
dotnet run -e TWITCH_CHANNEL_NAME=channel_name
```

## Usage

After running the project, as a terminal based application, it'll wait for you to **press any key** to grab the current timestamp of the live stream. It will then **copy the VOD link** with the timestamp to your **clipboard** and also print it in the terminal. Paste that whereever you want for your needs.
