# Wayfarer: Group Trip Planner

Wayfarer keeps a group trip's flights, stays, plans and shared costs in one
place. This plugin connects your assistant to your Wayfarer account, so you can
look things up and change them from a conversation.

## Use it

1. Install the plugin and connect Wayfarer. Your browser opens getwayfarer.com.
2. Sign in, or create an account.
3. Choose full access or read only, then Allow.

Then ask things like:

- "What do I have coming up, and what still isn't booked?"
- "Add dinner at 8 pm on Saturday to our Lisbon trip."
- "I paid 6,000 yen for the train. Split it evenly between everyone."

## What is in it

- A connection to the Wayfarer MCP server at `https://api.getwayfarer.com/mcp`.
- One skill, `trip-planning`, which tells the assistant how to find the right
  trip, mark plans and bookings, and split costs.

It runs no code on your computer.

## Data

The assistant sends its requests to `api.getwayfarer.com` and acts as you, so it
can see and change only what you can. What it reads goes to the company that runs
the assistant. It does not book travel or move money. Disconnect it any time in
Wayfarer under Settings, Connectors.

- Help: https://www.getwayfarer.com/assistants
- Support: https://www.getwayfarer.com/support
- Privacy: https://www.getwayfarer.com/privacy
- Terms: https://www.getwayfarer.com/terms

## License

Made by Shuyang Li. The files in this plugin are under the [MIT license](LICENSE).
The Wayfarer app and service are not.
